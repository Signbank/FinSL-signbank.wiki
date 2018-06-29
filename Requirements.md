# Software requirements

**This page is not kept up to date**, you can find up to date dependencies from the following links:

* Python: https://github.com/Signbank/FinSL-signbank/blob/master/requirements.txt
* JavaScript: https://github.com/Signbank/FinSL-signbank/blob/master/package.json

*Make sure you pick the correct tag/version/branch.*

## Software

* [django](https://docs.djangoproject.com/en/1.11/) version 1.11 (with latest updates)
* [python](https://docs.python.org/3/) 3 (version 3.4+)
* Relational database: 
    * [PostgreSQL](https://www.postgresql.org/) (recommended).   
    * or [MySQL](https://www.mysql.com/) (works, but not recommended)
* [git](https://git-scm.com/doc) version control system
* Linux server is recommended for best compatibility (FinSL-signbank not tested on Windows):
    * [CentOS](https://www.centos.org/)
    * [Debian](https://www.debian.org/)
    * It might be possible to deploy to some PaaS also, e.g. https://www.heroku.com/

## Third party dependencies

*Updated on 29th of June 2018*

### Python

* django-bootstrap3
    * Repository: https://github.com/dyve/django-bootstrap3
    * Docs: https://django-bootstrap3.readthedocs.org/en/latest/
* django-contrib-comments
    * Repository: https://github.com/django/django-contrib-comments
    * Docs: https://django-contrib-comments.readthedocs.io/
* django-modeltranslation
    * Repository: https://github.com/deschler/django-modeltranslation
    * Docs: http://django-modeltranslation.readthedocs.org/en/latest/
* django-reversion
    * Repository: https://github.com/etianen/django-reversion
    * Docs: https://django-reversion.readthedocs.org/en/latest/
* django-summernote
    * Repository: https://github.com/summernote/django-summernote/
* django-tagging
    * Repository: https://github.com/Fantomas42/django-tagging
    * Docs: http://django-tagging.readthedocs.org/en/develop/
* django-guardian
    * Repository: https://github.com/django-guardian/django-guardian
    * Docs: http://django-guardian.readthedocs.io/
* django-registration
    * Repository: https://github.com/ubernostrum/django-registration
    * Docs: https://django-registration.readthedocs.io/
* django-notifications-hq
    * Repository: https://github.com/django-notifications/django-notifications
    * PyPI: https://pypi.org/project/django-notifications-hq/
* psycopg2 (if used with PostgreSQL) *to be renamed to* **psycopg2-binary**
    * PyPI (psycopg2): https://pypi.org/project/psycopg2/
    * PyPI (psycopg2-binary): https://pypi.org/project/psycopg2-binary/
* MySQL-python (if used with MySQL)
    * PyPI: https://pypi.org/project/MySQL-python/

### JavaScript

JavaScript dependencies come with the project as static files, you shouldn't have to download them yourself with NPM.

If you want to upgrade a package yourself, make sure that you get the correct one (use *package.json* to do this). NPM is full of scam packages with similar names.

* TagManager
    * Repository: https://github.com/max-favilli/tagmanager.git
* at.js
    * NPM: https://www.npmjs.com/package/at.js
* bootstrap
    * NPM: https://www.npmjs.com/package/bootstrap
* jquery
    * NPM: https://www.npmjs.com/package/jquery
* jquery.caret
    * NPM: https://www.npmjs.com/package/jquery.caret
* mark.js
    * NPM: https://www.npmjs.com/package/mark.js
* recordrtc
    * NPM: https://www.npmjs.com/package/recordrtc
* sigma
    * NPM: https://www.npmjs.com/package/sigma
* typeahead.js
    * NPM: https://www.npmjs.com/package/typeahead.js
* cookieconsent
    * NPM: https://www.npmjs.com/package/cookieconsent