If you don't want your web site user to be able to reset query information (ie. clicking 'RESET' on the Queries page fails) you can run this as a user with privileges:

```
SELECT pg_stat_statements_reset();
```