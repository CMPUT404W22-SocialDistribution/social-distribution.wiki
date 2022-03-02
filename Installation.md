## Installation Guide for local usage
### Virtual Environment

- Set up a new virtual environment using your command line:

  `python3 -m venv env`

- Activate the virtual environment:

  `source env/bin/activate`

- If the activation was successful, 'env' will appear at the beginning of your command prompt

### Install Django and the dependencies


  `pip install -r requirements.txt`

### Make migrations and migrate
- Move to the directory that contains manage.py

  `python manage.py makemigrations` (optional)
  `python manage.py migrate`

### Run Django unit tests

**Note:** Errors of the form `ValueError: Missing staticfiles manifest entry ...` may occur for tests that rely on storage classes. Run `python manage.py collectstatic` to resolve these errors during future test runs.

  `python manage.py test`

### Run local server

  `python manage.py runserver`



