# Tayback

* Postgres
* Redis

## Installation

DigitalOcean has Rails image. This comes with Postgres and nginx.
Follow https://www.digitalocean.com/community/tutorials/how-to-use-the-ruby-on-rails-one-click-application-on-digitalocean

### Setting user for deployment

```
# adduser deployer

# passwd -l deployer # lock but not disabled so you can't use password anymore

# sudo su - deployer # setup ssh
deployer$ mkdir .ssh
deployer$ vi .ssh/authorized_keys # copy and paste your public ssh key, and make sure that you can access from your pc that has the public ssh key

# EDITOR=vi visudo  # deployer can use sudo without password
deployer ALL=(ALL) NOPASSWD:ALL # add this at the bottom

# vi /etc/ssh/sshd_config # no password auth by ssh
PasswordAuthentication no
# service ssh restart
```

### Setting for Capistrano

```
$ cd Tayback
$ vi Gemfile #comment in the below
gem 'capistrano-rails', group: :development 
$ cap install

$ ssh deployer@SERVER
$ vi .bashrc 
## 1) comment out like below in order to load env variable:
# If not running interactively, don't do anything
#case $- in
#    *i*) ;;
#      *) return;;
#esac

## 2) Add env for rails
export SECRET_KEY_BASE="yyyyy"
export APP_DATABASE_PASSWORD="xxxxxxx"
```

### others
```
# apt-get install redis-server # redis
# apt-get install postgresql postgresql-contrib # psql
```

## Deployment

```
$ bundle exec cap production deploy
```

## Start processes

```
### Server side
# service redis-server restart
# service unicorn restart
# service postgresql restart

### Local for dev
$ bundle exec sidekiq -q sidekiq 
```

## Database

```
 $ psql -h localhost -U rails -d Tayback_production # access to db
```

```
 $ RAILS_ENV=production bundle exec rake db:drop:all # after stop unicorn
 $ RAILS_ENV=production bundle exec rake db:setup
```