When you try to enable the query stats via PG Hero, you may be faced with an error message like "The database user does not have permission to enable query stats", because your app user doesn't has enough privileges.

You can solve this by enabling it manually with another user that has these privileges:

```sql
CREATE extension pg_stat_statements;
```

For example it will work with the "postgres" user.

Q:
```sql
CREATE extension pg_stat_statements;
ERROR:  function "pg_stat_statements_reset" already exists with same argument types
```
Still see "Query stats are available but not enabled" in pghero.