**You need to configure your postgres database.**

* Locate your postgres configuration file by
running the following query in postgres ```SHOW config_file;```

* Open your postgres.conf in an editor

* Add to your config ```shared_preload_libraries = 'pg_stat_statements'```  
Note that the template should contain a line ```shared_preload_libraries = ''``` that you can update

* Restart postgres

**FATAL: could not access file "pg_stat_statements": No such file or directory ... failed!**

If you get the above error it means you haven't installed the extension yet.  To do that, first install the `postgresql-contrib-9.3` package via apt-get, etc.  Once done create the extension via `create extension pg_stat_statements;`, then you you can set the shared_preload_libraries value.