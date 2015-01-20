# setup workspace

new custom private workspace

'''
gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
'''

'''
curl -L https://get.rvm.io | sudo bash -s stable --ruby
'''

'''
gem install rails
'''

# Postgres installation on Cloud9 IDE

add the following to your gemfile:

`gem 'pg'`

and run bundle command

change your database.yml file with the following:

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

## Initiate Postgres

start your postgres client
`sudo service postgresql start`

then connect to your postgres user
`sudo sudo -u postgres psql`

then define a password
`\password`

create own user
`create user "your_user" with password 'your_password' with superuser;`

create your own database
`create database "yourdb_development" owner "your_user";`

chech if your db exists
`\list`

find hba_file path and get its path
`show hba_file;`

exit postgres command line
`\q`

edit hba_file
`sudo sudo nano /etc/postgresql/9.3/main/pg_hba.conf`

change the word peer to md5, to read as follows
`local 	all 	all 	md5`

to exit file and save it
`ctrl x + Y`

restart postgresql server
`sudo service postgresql restart`