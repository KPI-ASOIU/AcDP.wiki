`➜ sudo apt-get install postgresql               `
`➜ sudo -u postgres psql                     `
`postgres=# create role acdp with createdb login password 'asoiu';`
`postgres=# \q`

І в файлику /etc/postgresql/9.1/main/pg_hba.conf замість 
`local   all             all                                     peer`
зробити
`local   all             all                                     md5`
