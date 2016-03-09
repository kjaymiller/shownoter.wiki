In order for shownotes to function you will need to create a file called config.py at the root directory. This will contain a secret key that is not stored in the repo. You will generate this key and add it to the file. Here is a template for the file

> `WTF_CSRF_ENABLED = True`

> `SECRET_KEY = '<insert your key here>'`