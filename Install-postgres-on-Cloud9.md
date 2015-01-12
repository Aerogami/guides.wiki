GEMFILE

`gem 'pg'`

and run bundle command

DATABASE.YML
```yml
default: &default
  adapter: postgresql
  encoding: unicode
  username: your_user
  password: your_password
  pool: 5
  template: template0

development:
  <<: *default
  database: yourdb_development

test:
  <<: *default
  database: yourdb_test
  
production:
  <<: *default
  database: yourdb_production
  password: <%= ENV['YOURDB_DATABASE_PASSWORD'] %>
```

INITIATE POSTGRESQL

1. sudo service postgresql start
2. sudo sudo -u postgres psql ( connect to postgres user )
3. \password - ( define a password )
4. create user "your_user" with password 'your_password' with superuser;
5. create database "yourdb_development" owner "your_user";
6. \list ( check if your db is there )
7. show hba_file; ( find hba_file path and get its path )
8. \q ( exit postgres command line )
9. sudo sudo nano /etc/postgresql/9.3/main/pg_hba.conf ( edit hba_file )
10. local 	all 	all 	md5 ( change peer to md5 )
11. ctrl x + Y ( to exit file and save it )
12. sudo service postgresql restart ( restart postgresql server )