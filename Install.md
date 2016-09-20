# Installation instructions #

Clone the repository to your machine
```bash
$ git clone https://github.com/Signbank/FinSL-signbank.git
```

Create a [virtual environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/)
```bash
$ pip install virtualenv
$ cd my_project_folder
$ virtualenv -p /usr/bin/python2.7 venv
$ source venv/bin/activate
```
If you need to deactivate the environment write:
```bash
$ deactivate
```
Install required apps
```bash
$ pip install -r /path/to/requirements.txt
Example: $ pip install -r signbank-fi/requirements.txt
```

Edit settings files in signbank-fi/signbank/settings/ and change the paths in
```python
# settings/production.py & settings/development.py
LOCALE_PATHS = (
    '/path/to/signbank-fi/locale',
)
MEDIA_ROOT = '/path/to/signbank-fi/media'
```

```python
# settings/development.py
LOGGING = { ...
...
'filename': '/path/you/want/debug.log'
...
}
DATABASE_NAME = '/path/you/want/signbank.db' # Incase you are using SQlite
```

```python
# settings/production.py

# IMPORTANT: The hostname that this signbank runs on, this prevents HTTP Host header attacks
ALLOWED_HOSTS = ['yourhost.here.com']

WSGI_FILE = '/path/to/signbank-fi/signbank/wsgi.py' # This will matter when you want to use a web server
```

Rename settings/settings_secret.py.template

```bash
$ mv settings/settings_secret.py.template settings/settings_secret.py
```

Edit settings/settings_secret.py

```python
# settings/settings_secret.py

# Make SECRET_KEY unique and do not share it with anyone
# You may use characters available in ASCII and you can also [generate a random one](http://www.miniwebtool.com/django-secret-key-generator/))
SECRET_KEY = 'yoursecretkey!"#¤%&/()=?'
ADMINS = (
    ('Your Name', 'your.email@address.com'),
)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': '/path/to/signbank.db',
    }
}

```
## Databases
We kindly recommend using PostgreSQL with FinSL-signbank, because django-framework is optimized to run on PostgreSQL. We have used MySQL in the past, but at least in our case we started to experience some problems with migrations.

### PostgreSQL
When you are ready to switch to a database server, [PostgreSQL](https://docs.djangoproject.com/en/1.8/ref/databases/#postgresql-notes) is our recommendation.

In your postgresql.conf make sure you have the following:
```
client_encoding = 'UTF8'
default_transaction_isolation = 'read committed'
timezone: 'UTC' # Because USE_TZ = True in FinSL-signbank
```

Edit settings/secret_settings.py
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'mydatabase',
        'USER': 'mydatabaseuser',
        'PASSWORD': 'mypassword',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}

```

Then install psycopg2 with pip when your virtual environment is activated.

```bash
$ pip install psycopg2
```

### MySQL
If your database of choice is [MySQL](https://docs.djangoproject.com/en/1.8/ref/databases/#mysql-notes), create my.cnf for your MySQL credentials

```bash
[client]
database = yourdatabasename
user = yourusername
password = "yourpassword"
host = host.name.com # Could be localhost, if the database is hosted on the local machine
port = 3306 # Or whichever is the correct one for your setting
default-character-set = utf8 # This is pretty much required with django
```
After done with my.cnf settings, make sure that the file is not accessible by anyone else than you

```bash
$ chmod 600 my.cnf
```
If you have problems with access by apache, place your my.cnf in a place where it can be accessed, or play with the user rights in the current location.

Edit settings/secret_settings.py
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'OPTIONS': {
            'read_default_file': '/path/to/my.cnf',
            'init_command': 'SET storage_engine=INNODB',
        },
    }
}

```

Then install MySQL-python with pip when your virtual environment is activated.

```bash
$ pip install MySQL-python
```

On RHEL and CentOS you might need additional packages, if the pip installing of MySQL-python is not working, you might try to install mariadb-devel. For debian based distributions the package name might be different.

```bash
$ sudo yum install mariadb-devel
```

It might be required that you install MySQL-python again with pip. Remove it and install it again without using the cache.

```bash
$ pip uninstall MySQL-python
$ pip install MySQL-python --no-cache
```

---

## Other settings

Change these settings in settings/base.py according to your needs
```python
# settings/base.py
TIME_ZONE = 'Europe/Helsinki'
LANGUAGE_CODE = 'fi' # examples: 'en-us', 'de', 'se'

# Enter the desired languages under this setting. These languages can be translated in the app.
LANGUAGES = (
    ('fi', _('Finnish')),
    ('en', _('English')),
)
```

### ~~Install ffmpeg~~

**NOTE: ffmpeg is not needed currently**

Download it from [https://www.ffmpeg.org/download.html](https://www.ffmpeg.org/download.html) or install from your repositories:

* Debian: apt-get install ffmpeg
* Red Hat/CentOS: yum install ffmpeg

After installing ffmpeg, you need to point the 'ffmpeg' symbolic link to the right location
```bash
$ ln -sfn /path/to/ffmpeg-folder/ffmpeg /path/to/signbank/ffmpeg
```
### Database migration
Once we have handled all the settings, we can migrate the database.

Make sure you are in your environment

```bash
$ source /path/to/venv/bin/activate
```

Then migrate
```bash
$ python signbank-fi/bin/develop.py migrate
```

*Note: In MySQL you might need to change the default collation, if the utf8_general_ci doesn't match your languages alphabetical order. You might need to do this to all the tables of the signbank app (not on the ones that begin with django_ or auth_).*
*Take a look at: [http://dev.mysql.com/doc/refman/5.7/en/charset-unicode-sets.html](http://dev.mysql.com/doc/refman/5.7/en/charset-unicode-sets.html) and [https://docs.djangoproject.com/en/1.8/ref/databases/#collation-settings](https://docs.djangoproject.com/en/1.8/ref/databases/#collation-settings)*

Run djangos test/development server to see if it works

```bash
# Run locally, only accessible from the machine you are running signbank with
$ python signbank-fi/bin/develop.py runserver localhost:8000

# Or run in your network/internet by entering your IPaddress or your hostname
$ python signbank-fi/bin/develop.py runserver 80.12.16.10:8000 # Change the port if needed

```

### Setting the symbolic links

FinSL-signbank uses symbolic links to determine some paths, for example where to store the videos. Remember that these are linux-style symbolic links and might not work on Windows based machines.

It is an easy way to manage the directories outside of the configs and code.

These are the symbolic links FinSL-signbank uses:

**~~ffmpeg~~**

Sets a symbolic link to the ffmpeg executable (video conversion).

**media/admin**

Sets a link to your virtual environments djangos admin-pages' static files (css and javascript).

**media/django_summernote**

Summernote static files directory.

**media/glossvideo/**

Sets the directory where to store *Gloss videos*.

**media/pagesvideo/**

The directory where to store videos added to the site (static pages).

To change the symbolic links

```bash
# For files
$ ln -sf /path/to/sourcefile symlink_name
# For directories
$ ln -sfn /path/to/sourcedir/ symlink_name
```

### Configuring FinSL-signbank to work with Apache and mod_wsgi

This process can differ between linux distributions. Take a look at [django documentation](https://docs.djangoproject.com/en/1.8/howto/deployment/wsgi/)

You can read about the settings in [django documentation](https://docs.djangoproject.com/en/1.8/howto/deployment/wsgi/), like mentioned earlier. These settings work with CentOS7 and apache httpd 2.4. The location of the configurations vary between linux distributions. It is important to note that you should definitely store FinSL-signbank and django files outside of the path your webserver serves to the web (f.ex. /var/www/), I suggest that you store the files inside your /home/ folder. This way you avoid the risk of your settings, code and files being accessible from the web. Your wsgi.py file should be located at signbank-fi/signbank/wsgi.py.

```bash
#/etc/httpd/conf/httpd.conf
# These lines set the WSGI directories for FinSL-signbank and django
WSGIScriptAlias / /path/to/signbank-fi/signbank/wsgi.py
WSGIDaemonProcess signbank-fi python-path=/path/to/signbank-fi:/path/to/python-virtual-environment/lib/python2.7/site-packages
WSGIProcessGroup signbank-fi

<Directory /path/to/signbank-fi/signbank>
  Options +FollowSymLinks -ExecCGI
<Files wsgi.py>
  Require all granted
</Files>
</Directory>

# Creates alias for /media as /static
Alias /static /path/to/signbank-fi/media
# Sets robots.txt to be accessible at /robots.txt
Alias /robots.txt /path/to/signbank-fi/media/robots.txt
# Sets favicon.ico to be accessible at /favicon.ico
Alias /favicon.ico /path/to/signbank-fi/favicon.ico

# Create alias for /media/ directory
Alias /media /path/to/signbank-fi/media
# Gives access to /media directory
<Directory /path/to/signbank-fi/media>
  Require all granted
</Directory>
```

### Apache envvars
If you are running Signbank with apache (or proably any web server), make sure it is running on the right locale.
For example in CentOS Apache seemed to run on LANG=C by default.
To avoid problems with non-ascii characters, 
add these values to your web server evnvvars (in CentOS /etc/sysconfig/httpd):

```bash
LANG='en_US.UTF-8'
LC_ALL='en_US.UTF-8'
```