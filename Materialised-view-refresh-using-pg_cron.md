### Materialized view refresh implemented using pg_cron

```
SELECT * FROM cron.job;
```
Yields below outcome
 jobid |   schedule   |                             command                             | nodename  | nodeport | database | username | active |         jobname          
-------+--------------+-----------------------------------------------------------------+-----------+----------+----------+----------+--------+--------------------------
     1 | */30 * * * * | REFRESH MATERIALIZED VIEW CONCURRENTLY pharma.mv_daily_revenue; | localhost |     5432 | pharma   | postgres | t      | refresh-mv_daily_revenue


### You can also check execution logs later via:
```
SELECT * FROM cron.job_run_details ORDER BY start_time DESC LIMIT 5;
```

All the above commands can be executed only by super users