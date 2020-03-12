# Postgresql installation
### Postgresql rpms and startup  
* rpm -ivh  pgdg-redhat-repo-latest.noarch.rpm 
* /usr/pgsql-12/bin/postgresql-12-setup initdb
* /var/lib/pgsql/12/data
* systemctl start postgresql-12.service

### PSQL : https://www.postgresqltutorial.com/
* Connect to database sample1 : psql sample1 root
* Create database: Create database <db_name>
* https://www.postgresqltutorial.com/postgresql-cheat-sheet/
