## What we use

The whole setup is based on VirtualBox virtual machine wrapped on a high level with Vagrant. We are using setup provided by [@florczakraf](https://github.com/florczakraf).

The whole system is based on Django (version 2.0.8) and PostgreSQL (ver. 9.5).

## Environment setup

1. Install VirtualBox and Vagrant.
2. Clone this repository ( https://github.com/iiuni/projektzapisy ). Its directory will be shared with the virtual machine. Let's call it **project directory**. The root directory of Django application — `zapisy` — will be called **app directory**.
3. Run `vagrant up` inside *project directory*.

## Project setup

1. SSH into your virtual machine (run `vagrant ssh` in _project directory_).
2. Go to `/vagrant` — if you run `ls` here, you will see the directories shared with your OS. You should be able to access the _app directory_ from here.
3. Execute `mkdir /vagrant/zapisy/logs` - it will create a log directory for you.
4. Download a database dump from the `db_backups` Slack channel. You will probably need `7z` to decompress it. Save it somewhere in the _root directory_ so that it can be accessed from the virtual machine. Then run `run db load /vagrant/ii_zapisy_dump_dev.sql` (assuming you saved it directly in the _root directory_).
5. In development database dumps every user has their password set to `pass`. If you need an account with administrative privileges, use `mbiernacka`.

## Running the server

1. Go to _app directory_
2. Run `run server`. This will run the Django development server and compile all frontend assets with Webpack.
Builds are incremental, so when you first run it you will need to wait around 30 seconds; subsequent builds are much
faster as they only rebuild files that have changed
3. Now you can launch `localhost:8000` in your web browser. :+1: 

## Worth noting

* You can quit the VM with `exit` command (or just CTRL-D)
* You can safely turn off the virtual machine by running `vagrant halt` inside the _project directory_ (when you're outside the VM).

# Troubleshooting

### Error when launching Django's server - `ValueError: unknown locale: UTF-8`

You most probably are a Mac user. You just need to export some variables in your shell's configuration.

For Bash users, add the lines listed below to `~/.bash_profile`. For ZSH users, it's `~/.zshrc`:

````
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
````