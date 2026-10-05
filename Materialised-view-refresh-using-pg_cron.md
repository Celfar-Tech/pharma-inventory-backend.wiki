### Materialized view refresh implemented using pg_cron

### Login as super user in `root@129.121.135.236`
```
sudo -i -u postgres psql
\c pharma
```

```
SELECT * FROM cron.job;
SELECT * FROM cron.job_run_details  where jobid= 3 ORDER BY runid desc LIMIT 1;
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