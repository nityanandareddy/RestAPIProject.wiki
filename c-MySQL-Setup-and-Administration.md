Welcome to the RestAPIProject wiki!
### RDS Setup and Parameter Groups

By default, an RDS root account is not a "real" root and certain DDL operations will not not run.  This can generally be overcome by changing specific Parameter Group options.  

Below is list of known required Parameter Group tweaks:
* log_bin_trust_function_creators = 1 - see: http://wiki.ispirer.com/sqlways/troubleshooting-guide/mysql/import/binary-logging

### Restoring from RDS Backups
Amazon RDS services creates automatic nightly snapshots of each DB.  Use the AWS control panel to restore one of those snapshots.

### Manual Backup / Resore with 'mysqldump'

mysqldump is a command line tool that will export an entire database into a single file that can be reimported int any other mysql db.

The following exports the 'server8' db out of an RDS instance to a local file 'server8.bak.sql'.  The -p option will force an interactive password prompt.

```bash
mysqldump -u liftAdmin -p -h liftprod.cwf1nqwkubwc.us-east-1.rds.amazonaws.com server8 > server8.bak.sql
```

Once the file has finished exporting, you can feed it to the 'mysql' command to execute the sql on a given server resulting in the DB being recreated.  The db needs to exist (probably empty) on the target server before running the command.

```bash
mysql -u liftAdmin -p -h dev-stage.cwf1nqwkubwc.us-east-1.rds.amazonaws.com ck-r8-dev-portal < server8.bak.sql
```



