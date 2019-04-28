This documentation assumes that this repository has been cloned to `/opt/cybersec-project/`.

# Dependencies

Create a Python virtual environment. This is **strongly** suggested. Install `pip` and `virtualenv` system-wide

```shell
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
sudo python3 get-pip.py
```

**Important:** Ensure that `pip` was installed for Python 3.

```shell
$ pip --version
pip 19.1 from /usr/lib/python3.6/site-packages/pip (python 3.6)
```

It can be difficult to juggle `pip` installations for multiple versions of Python. If the above installation failed (and only if it failed), install `pip3` from your distribution repositories. This version of `pip3` is out of date, and should be avoided.

```shell
# Only if get-pip.py failed
sudo apt install python3-pip
# sudo dnf install python3-pip
# sudo yum install python3-pip
```

If this step was necessary, replace the system-wide uses of `pip` with `pip3`. It is important to mention, however, that once the virtualenv is activated, you will use the `pip` installed *inside* the virtualenv.

```shell
sudo -H pip install --upgrade virtualenv
```

Create a virtualenv for this project in the location of your choice.

```shell
mkdir -p /opt/virtualenvs
virtualenv --python=python3 /opt/virtualenvs/cybered
source /opt/virtualenvs/cybered/bin/activate
```

```shell
$ which pip
/opt/virtualenvs/cybered/bin/pip
```

After activating the virtualenv, install the Python library prerequisites

```shell
# sudo dnf install python3-dev
# sudo yum install python3-dev
sudo apt install python3-dev
pip install --requirement requirements.txt
```

**Important:** Run `python3 /opt/cybersec-project/cybered/manage.py collectstatic` to collect all static files into the appropriate directory.

Install uWSGI system-wide in one of the recommended ways from the uWSGI [documentation](https://uwsgi-docs.readthedocs.io/en/latest/Install.html).

```shell
# Deactivate the virtualenv so that pip will install systemwide.
deactivate
sudo -H pip install uwsgi
```

# Secret Creation

In order to prevent arbitrary code execution, there must be a secret file located in `/etc/django/secret.txt`. Create this file by running the following script, or similar.

```python
#!/usr/bin/env python3
import argparse
import os
import secrets
import sys
from pathlib import Path


def parse_args():
    parser = argparse.ArgumentParser(description='Generates and saves the Django secret key.')

    parser.add_argument('-n', '--dryrun',
                        action='store_true',
                        default=False,
                        help='Perform a verbose dry run.')

    parser.add_argument('--path',
                        type=str,
                        default='/etc/django/secret.txt',
                        help='The path to save the secret to.')

    return parser.parse_args()


def main(args):
    secret = secrets.token_hex(256)
    path = Path(args.path)

    if args.dryrun:
        print('NOTE: Dry run. Generated:', secret)
        if not path.parent.exists():
            print('NOTE:', str(path.parent), 'doesn\'t exist!')
    else:
        if not path.parent.exists():
            print('NOTE:', str(path.parent), 'doesn\'t exist! Making!')
            path.parent.mkdir()
        print('Writing secret!')
        with open(path, 'w') as f:
            f.write(secret + '\n')

if __name__ == '__main__':
    arguments = parse_args()

    # Only require sudo privileges if we're running the script for real.
    if not arguments.dryrun and os.getuid() != 0:
        print('Script must be ran as root.')
        sys.exit(0)

    main(arguments)
```

# uWSGI

Create the following uWSGI configuration file in `/etc/uwsgi/vassals/`.

```shell
mkdir -p /etc/uwsgi/vassals
mkdir -p /var/log/uwsgi
sudo vim /etc/uwsgi/vassals/cybered.ini
```

```ini
[uwsgi]

# The Django project path
chdir = /opt/cybersec-project/cybered/
module = cybered.wsgi

master = true
# Maximum number of worker processes
processes = 10
socket = /tmp/cybered.sock
uid = www-data
gid = www-data

# Clear environment on exit
vacuum = true

# Log output.
logto = /var/log/uwsgi/cybered.log
```

This configuration file is for the `cybered` *vassal*, which is loyal to the uWSGI *emperor*. So create the following config file for the emperor.

```shell
sudo vim /etc/uwsgi/emperor.ini
```

```ini
[uwsgi]

emperor = /etc/uwsgi/vassals/
uid = www-data
gid = www-data
```

Now create a Systemd service to start the uWSGI emperor.

```shell
sudo vim /etc/systemd/system/emperor.service
```

```ini
[Unit]
Description=uWSGI Emperor service
After=syslog.target

[Service]
ExecStart=/usr/local/bin/uwsgi --ini /etc/uwsgi/emperor.ini --logto /var/log/uwsgi/emperor.log --emperor-nofollow
User=www-data
Group=www-data
# Requires systemd version 211 or newer
RuntimeDirectory=uwsgi
Restart=always
KillSignal=SIGQUIT
Type=notify
StandardError=syslog
NotifyAccess=all

[Install]
WantedBy=multi-user.target
```

Then the emperor *should* restart the `cybered` uWSGI vassal any time it's `touch`ed:

```shell
sudo touch --no-dereference /etc/uwsgi/vassals/cybered.ini
```

Or you can restart the whole emperor with

```shell
sudo service emperor restart
```

# Deployment with Nginx

Given the above uWSGI configuration, it's simple to create an Nginx configuration. Note that this will require the CyberEd project be given its own subdomain.

```shell
sudo vim /etc/nginx/sites-available/cybered.conf
```

```nginx
# The upstream component Nginx needs to connect to; I.e., the Django project.
upstream django {
    server unix:///tmp/cybered.sock;
}

server {
    # Either server address or fully-qualified domain name.
    server_name cybered.localhost cybered.example.com;
    listen 80;

    charset utf-8;

    # Max upload size;
    client_max_body_size 16M;

    # Django static content
    location /static {
        alias /opt/cybersec-project/staticroot;
    }

    # Root
    location / {
        uwsgi_pass django;
        include /opt/cybersec-project/uwsgi_params;
    }
}
```

**Important:** The FQDN or IP address listed in the `server_name` field **must** be listed in [`cybered.src.release_settings.get_allowed_hosts()`](https://github.com/Notgnoshi/cybersec-project/blob/master/cybered/cybered/src/release_settings.py).

We *highly* recommend using [Certbot](https://certbot.eff.org/) to set up LetsEncrypt HTTPS certificates.

Then symlink `/etc/nginx/sites-available/cybered.conf` to `/etc/nginx/sites-enabled/cybered.conf` to enable the site.

```shell
sudo ln -s /etc/nginx/sites-available/cybered.conf /etc/nginx/sites-enabled/cybered.conf
```

and restart Nginx

```shell
sudo service nginx restart
```

# Deployment with Apache

**TODO**