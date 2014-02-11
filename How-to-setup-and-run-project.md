# How to setup and run project
### Setup database
First, install PostgreSQL and create role for project to access PostgreSQL:
[How to setup PostgreSQL](https://github.com/KPI-ASOIU/AcDP/wiki/How-to-setup-PostgreSQL).

Second, in project's folder run this to create database:
```
rake db:create
```
Third, add tables to database:
```
rake db:migrate
```
### Create default data for project
**Create default user**
```
rake db:seed
```
(open db/seeds.rb to know user's login and password)

**Create students**

Open rails console:
```
rails c
```
And generate 200 student users:
```
FactoryGirl.create_list(:user_student, 200)
```
### Run project
Install gems:
```
bundle install
```
Start rails server:
```
rails s
```
Adress: `http://localhost:3000`