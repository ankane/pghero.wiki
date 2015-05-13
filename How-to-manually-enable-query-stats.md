When you try to enable the query stats via PG Hero, you may be faced with an error message like "The database user does not have permission to enable query stats", because your app user doesn't has enough privileges.

You can solve this by enabling it manually with another user that has these privileges:

```sql
CREATE extension pg_stat_statements;
```

For example it will work with the "postgres" user.

You will need also to update your `postgresql.conf` file as follows:

```
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = all
```

**NB** These changes require database restart.
