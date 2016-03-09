## What do we use

The whole setup is based on VirtualBox virtual machine wrapped on a high level with Vagrant. We are using setup provided by [@florczakraf](https://github.com/florczakraf).

The whole system is based on Django (now it's version 1.4) and PostgreSQL (ver. 9.5).

## You will need

1. Installed VirtualBox and Vagrant
2. Database dump
3. Access to this repository: https://github.com/florczakraf/zapisy_env (in case it is not open after some time)

## Setup environment

1. Install VirtualBox and Vagrant.
2. Clone this repository: [florczakraf/zapisy_env](https://github.com/florczakraf/zapisy_env). 
3. run `vagrant up` in this repository's directory. It will be the *main project directory*.
4. Clone this repository ( https://github.com/lewymati/projektzapisy ) inside of the _main project directory_. This directory will be shared with the virtual machine. Let's call it *project directory*. The root directory of Django application will be called *app directory*
5. Copy database dump (`.sql` file, not `.sql.gz`) into _main project directory_.

## Setup project

1. SSH into your virtual machine (run `vagrant ssh` in _main project directory_).
2. Run `prepare-env` bash alias. You always need to run this script.
3. Go to `/var/www` - if you run `ls` here, you will see the directories shared with your OS. You should be able to access the _project directory_ from here.
4. Copy the `settings_local.py` file into `<project_directory>/zapisy`. 
5. Import DB backup running `sudo su - postgres -c "psql -f <absolute_path_to_dump> fereol"`.
6. Change password for one of the admin users, eg. `user_19`. You can do it by running `python manage.py changepassword user_19` inside _app directory_.

## Running the server

1. SSH to virtual machine and run `prepare-env`.
2. Go to _app directory_
3. Run `python manage.py runserver 0.0.0.0:8000`
4. Now you can launch `localhost:8002` on your machine's web browser. :+1: 

## Worth noting

 * You should always run `prepare-env` after SSH-ing into virtual machine
 * You can turn-off the virtual machine by running `vagrant halt` inside the _main project directory_

# Troubleshooting

### Error when launching Django's server - `ValueError: unknown locale: UTF-8`

You most probably are a Mac user. You just need to export some variables in your shell's configuration.

For Bash users, add the lines listed below to `~/.bash_profile`. For ZSH users, it's `~/.zshrc`:

````
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
````