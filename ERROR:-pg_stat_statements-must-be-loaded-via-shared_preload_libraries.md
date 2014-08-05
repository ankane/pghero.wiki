You need to configure your postgres database.

* Locate your postgres configuration file by
running the following query in postgres ```SHOW config_file;```

* Open your postgres.conf in an editor

* Add to your config ```shared_preload_libraries = 'pg_stat_statements'```  
Note that the template should contain a line ```shared_preload_libraries = ''``` that you can update

* Restart postgres