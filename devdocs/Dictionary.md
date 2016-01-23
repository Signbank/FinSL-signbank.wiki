# Dictionary #

Dictionary has the most critical information of Signbank-fi.
It holds the dictionary information of Signs/Glosses, everything that directly has something to do with the Glosses can be found inside the dictionary application.

**Models**

Models (dictionary/models.py) hold all the database centric things.
The relations and tables are created in models, so if you need to change something in there, models.py is the place for that.

**Forms**

Forms (dictionary/forms.py) hold all the information about the forms used by dictionary.
If you need to change the forms edit forms.py. Some things about the forms should be directly edited in the models, because the models initially decide what kind of information to hold. If for example the models have a [BooleanField](https://docs.djangoproject.com/en/1.8/ref/models/fields/#booleanfield), it limits the behaviour of the forms somewhat because Booleans have only two possible values (true and false).

**Views**

Views handle the HTTP part of django.