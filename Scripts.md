## SCRIPTS CODESHIP

## SETUP
--We support all major Python versions. Please see our documentation for a full list.

--https://documentation.codeship.com/basic/languages-frameworks/python/

--By default we use the Python version specified in via the PYENV_VERSION environment

--variable and fall back to the latest version from the 2.7 release branch.

--pyenv local 3.6

export CHROMEDRIVER_VERSION=2.31

\curl -sSL https://raw.githubusercontent.com/codeship/scripts/master/packages/chromedriver.sh | bash -s

pip install -r requirements.txt

--Run database migrations

python manage.py migrate --noinput

## TEST
nohup bash -c "python manage.py testserver myData.json 2>&1 &" && sleep 4

--echo "from django.contrib.auth.models import User; User.objects.create_superuser('admin', 'admin@example.com', 'useradmin')" | python manage.py shell

--python manage.py runserver

python manage.py test --keepdb --noinput

--Run tests in parallel to speed up the build time.

--This requires your tests to be properly isolated from each other.

--See https://docs.djangoproject.com/en/1.11/ref/django-admin/#cmdoption-test-parallel

--pip install tblib

--python manage.py test --parallel=4 --noinput
