You may faced with the problem like "The database user does not have permission to enable query stats", because your app user don't has enough privileges.

Quick solving is to enable it manually under another user with privileges:
```
CREATE extension pg_stat_statements;
```

For example, it will be works under "postgres" user.