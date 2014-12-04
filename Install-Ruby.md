# Installing server when using Windows (via VirtualBox)

# First steps, downloading

1. Download VirtualBox from [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
2. Download Ubuntu image (32-bit) from [http://www.ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop)

# Installing
1. Install VirtualBox
2. Install Ubuntu inside VirtualBox using this guide: [http://www.psychocats.net/ubuntu/virtualbox](http://www.psychocats.net/ubuntu/virtualbox)

# Boot to Ubuntu

1. To make VB use nice, you need to install some Guest additions, open Terminal in Ubuntu and
do `sudo apt-get install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11`
to install guest packages.
2. After install, reboot the virtual machine
3. Now the screen size should be better :) You can use some resizing from View -options.

# Install PostgreSQL
1. `sudo apt-get install postgresql postgresql-contrib`
2. Install graphical tool for PostgreSQL: `sudo apt-get install pgadmin3`
3. Set password for PostgreSQL user

3.1 `sudo -u postgres psql postgres`

3.2 Then a postgres prompt opens. Type `\password postgres` and then insert a new password. A kind of password that you will remember for ever! ;)

3.3 Exit postgres prompt by entering `\q`

# Install Ruby 2.1.3
.. using this guide: [http://ryanbigg.com/2014/10/ubuntu-ruby-ruby-install-chruby-and-you/](http://ryanbigg.com/2014/10/ubuntu-ruby-ruby-install-chruby-and-you/)
Install the package mentioned in Postgre chapter

# Install Git
`sudo apt-get install git-core`

# Clone repo
Go to folder where you want to put your coding stuff (like "/code").

`git clone git@github.com:NFC-Orienteering/orienteering_app.git` (if you have SSH configured, if not check [Github SSH page](https://help.github.com/articles/generating-ssh-keys/)

or just clone via https `git clone https://github.com/NFC-Orienteering/orienteering_app.git`

# Working with Ruby on Rails

`cd orienteering_app`

Run command `bundle` and Ruby will download needed gem dependencies.

When I first tried to run the server I got error from ExecJS saying I don't have JS runtime. The fix is to add line `gem 'therubyracer'` to file _Gemfile_. After this use command `bundle install` to install _therubyracer_.

## Configs
Next step is to setup configs for secrets and database.

1. Copy _config/secrets.example.yml_ to _config/secrets.yml_. Edit data as you like, set at least username and own password.

2. Copy _config/database.example.yml_ to _config/database.yml_. Here you need to input **username** which is located in common: section, and you need to input postgres **password** for each environment. If you followed steps in Install PostgreSQL chapter, username is _postgres_ and password is the one you set when installed Postgres.

## Set user to PostgreSQL
Open ruby console with `rails c`.

Then input `CreateAdminService.new.call`. This will create user based on _secret.yml_ file you edited in previous step.

Exit Ruby console with `exit`.

## Start server
`rails s` and then open your browser and surf to [localhost:3000](http://localhost:3000)

Hopefully it runs... :)






