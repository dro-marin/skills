# Usage queries (read-only)

Database: `~/.local/share/opencode/opencode.db` by default (it can grow to many GB). Always open it with `sqlite3 -readonly`, and run big scans with `nice` on shared machines.

Model calls live in `session_message` with `type='assistant'`. Useful fields in the `data` JSON column:

| Field | Meaning |
|---|---|
| `$.agent` | agent name |
| `$.model.providerID`, `$.model.id`, `$.model.variant` | provider, model, effort variant |
| `$.cost` | API-equivalent USD (often 0 for flat-rate plans) |
| `$.tokens.input`, `$.tokens.output`, `$.tokens.reasoning` | token counts |
| `$.tokens.cache.read`, `$.tokens.cache.write` | prompt-cache tokens |

`time_created` is epoch milliseconds; `seq` orders messages within a session. Some OpenCode versions also have an older `message` table that is no longer updated: query `session_message`, and check `.tables` if a query returns nothing.

## Per day, per agent (tell history from a live misconfiguration)

```sql
select json_extract(data,'$.agent') agent,
       date(time_created/1000,'unixepoch','localtime') day,
       json_extract(data,'$.model.providerID')||'/'||json_extract(data,'$.model.id') model,
       count(*) n
from session_message
where type='assistant' and time_created > (strftime('%s','now')-7*86400)*1000
  and json_extract(data,'$.agent') in ('general','explore')
group by 1,2,3 order by 1,2;
```

## Effort variant mix for one agent

```sql
select coalesce(json_extract(data,'$.model.variant'),'default') variant, count(*),
       round(sum(json_extract(data,'$.cost')),0) usd
from session_message
where type='assistant' and json_extract(data,'$.agent')='build'
  and time_created > (strftime('%s','now')-7*86400)*1000
group by 1;
```

## Sessions costing the most (long-session check)

```sql
select session_id, count(*) turns, round(sum(json_extract(data,'$.cost')),0) usd,
       round(sum(json_extract(data,'$.tokens.cache.read'))/1e6,0) cache_read_M
from session_message
where type='assistant' and json_extract(data,'$.model.providerID')='anthropic'
  and time_created > (strftime('%s','now')-7*86400)*1000
group by 1 order by usd desc limit 10;
```

Session titles: `opencode session list` (current project only), or the `session_v2` table. Older OpenCode versions use `session` instead. A database can contain both, with `session` no longer updated, so check which one is current:

```sql
select 'session' tbl, datetime(max(time_updated)/1000,'unixepoch') last_update from session
union all
select 'session_v2', datetime(max(time_updated)/1000,'unixepoch') from session_v2;
```

If this fails with `no such table`, use whichever one `.tables` lists. The two queries below use `session_v2`; if yours is `session`, change the name and remove the `fork_session_id` line, which that table doesn't have.

## Token totals, main sessions vs child sessions

```sql
select case when s.id is null then 'unknown' when s.parent_id is null then 'main' else 'child' end kind,
       count(distinct m.session_id) sessions, count(*) calls,
       round(sum(json_extract(m.data,'$.tokens.input'))/1e6,1) input_M,
       round(sum(json_extract(m.data,'$.tokens.cache.read'))/1e6,1) cache_read_M,
       round(sum(json_extract(m.data,'$.tokens.cache.write'))/1e6,1) cache_write_M,
       round(sum(json_extract(m.data,'$.tokens.output'))/1e6,1) output_M,
       round(sum(json_extract(m.data,'$.tokens.reasoning'))/1e6,1) reasoning_M,
       sum(json_extract(m.data,'$.tokens.input') is null) calls_without_tokens
from session_message m left join session_v2 s on s.id = m.session_id
where m.type='assistant' and m.time_created > (strftime('%s','now')-7*86400)*1000
group by 1;
```

## Median first-call input per agent

Covers sessions created inside the window, except forks, which start with copied history. Sessions whose first call recorded no tokens are skipped. This can take a minute or more on a database of many GB.

```sql
with calls as (
  select m.session_id, json_extract(m.data,'$.agent') agent,
         coalesce(json_extract(m.data,'$.tokens.input'),0)
         + coalesce(json_extract(m.data,'$.tokens.cache.read'),0)
         + coalesce(json_extract(m.data,'$.tokens.cache.write'),0) input,
         row_number() over (partition by m.session_id order by m.seq) n
  from session_v2 s join session_message m on m.session_id = s.id
  where m.type='assistant' and s.time_created > (strftime('%s','now')-7*86400)*1000
    and s.fork_session_id is null
  ),
firsts as (
  select agent, input,
         row_number() over (partition by agent order by input) r,
         count(*) over (partition by agent) c
  from calls
  where n = 1 and input > 0)
select agent, max(c) sessions, round(avg(input)) median_input
from firsts where r in ((c+1)/2, (c+2)/2)
group by 1 order by 3 desc;
```
