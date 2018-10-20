## What do we use

The whole setup is based on VirtualBox virtual machine wrapped on a high level with Vagrant. We are using setup provided by [@florczakraf](https://github.com/florczakraf).

The whole system is based on Django (now it's version 1.11.9) and PostgreSQL (ver. 9.5).

## You will need

1. Installed VirtualBox and Vagrant
2. Database dump

## Setup environment

1. Install VirtualBox and Vagrant.
2. Clone this repository ( https://github.com/lewymati/projektzapisy ). It's directory will be shared with the virtual machine. Let's call it **project directory**. The root directory of Django application — `zapisy` — will be called **app directory**.
3. Run `vagrant up` inside *project directory*. **WARNING**: if you're using Windows, you need to do this with administrative rights or you will encounter errors: `error An unexpected error occurred: "EPROTO: protocol error, symlink ..."
4. Copy database dump (`.sql` file, not `.sql.gz`) into _project directory_.

## Setup project

1. SSH into your virtual machine (run `vagrant ssh` in _project directory_).
2. Go to `/vagrant` — if you run `ls` here, you will see the directories shared with your OS. You should be able to access the _app directory_ from here.
3. Execute `mkdir /vagrant/zapisy/logs` - it will create a log directory for you.
4. Run `run db load PATH` where _PATH_ is a path to your dump `.sql` file.
5. You can login as `przemka` using password `pass`. If you want to log as another user you can use command `./manage.py changepassword USERNAME`
(or equivalently `run dc 'changepassword USERNAME'`)

## Running the server

1. Go to _app directory_
2. Run `run server`
3. Now you can launch `localhost:8002` on your machine's web browser. :+1: 

## Worth noting

* You can quit the VM with `exit` command.
* You can safely turn off the virtual machine by running `vagrant halt` inside the _project directory_ (when you're outside the VM).

# Troubleshooting

### Error when launching Django's server - `ValueError: unknown locale: UTF-8`

You most probably are a Mac user. You just need to export some variables in your shell's configuration.

For Bash users, add the lines listed below to `~/.bash_profile`. For ZSH users, it's `~/.zshrc`:

````
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
````

### `EPROTO: Protocol error...` after doing `run server`
If you're running Windows, be sure to run `vagrant up` from a shell with administrative rights