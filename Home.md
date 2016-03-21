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

```

### Redis
```
# apt-get install redis-server
```

## Start process

### Redis
```
# service redis-server restart
```

## Database

```
 $ psql -h localhost -U rails -d Tayback_production # access to db
```
