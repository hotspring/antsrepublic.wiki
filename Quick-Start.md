# Welcome to the antsrepublic wiki!

本文只针对mac 的开发环境搭建

## install
* git
* brew
* gpg
* rvm
* mariadb

### 0 install git

https://git-scm.com/downloads

### 1 install brew

http://brew.sh/index_zh-cn.html

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

### 2 install gpg

https://www.gnupg.org/
    
    brew install gpg

### 3 install rvm

https://rvm.io/

    gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    
    \curl -sSL https://get.rvm.io | bash

### 3 install mariadb

https://mariadb.com/kb/en/mariadb/building-mariadb-on-mac-os-x-using-homebrew/

    brew install mariadb

### 4 clone project

    git clone git@github.com:ken-wong/antsrepublic.git

### 5 install ruby & bundler & rails

https://ruby-china.org/wiki/install_ruby_guide
    
    rvm install 2.3.0
    
    rvm use 2.3.0 --default

    gem install bundler
    
    gem install rails

## setup

进入主目录

    cd antsrepublic

设置数据库 database.yml

    cp config/database.yml.default config/database.yml

    cp config/secrets.yml.default config/secrets.yml
    
依赖安装

    bundle install

init rails

    rake db:create
    rake db:schema:load
    rake db:seed

启动项目
 
    rails s

访问项目

    http://localhost:3000
    