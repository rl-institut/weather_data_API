# weather_data_API

Web API used to get weather data directly and not have to wait ERA5 query to return values

[![Built with Cookiecutter Django](https://img.shields.io/badge/built%20with-Cookiecutter%20Django-ff69b4.svg?logo=cookiecutter)](https://github.com/cookiecutter/cookiecutter-django/)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

License: MIT

## Settings

Moved to [settings](https://cookiecutter-django.readthedocs.io/en/latest/1-getting-started/settings.html).

### Update datasets within Docker

One can use the python script `weather_data_api/dl_data.py` to download the data from the climate datastore (CDS)

For this, one needs to create the credentials file for using cdsapi:

echo -e "url: https://ecds.ecmwf.int/api\nkey: <insert your key here>" > ~/.cdsapirc

This could be done with ENV variables CDSAPI_KEY in the Dockerfile for example:

echo -e "url: https://ecds.ecmwf.int/api\nkey: $CDSAPI_KEY" > ~/.cdsapirc

As the datasets can be quite long to download, it is recommanded to install tmux within the docker container and then tmux attach -t era5 before one launch the script with python dl_data.py such that the script continues even if ssh connection is terminated.


## Basic Commands

### Setting Up Your Users

- To create a **normal user account**, just go to Sign Up and fill out the form. Once you submit it, you'll see a "Verify Your E-mail Address" page. Go to your console to see a simulated email verification message. Copy the link into your browser. Now the user's email should be verified and ready to go.

- To create a **superuser account**, use this command:

      $ python manage.py createsuperuser

For convenience, you can keep your normal user logged in on Chrome and your superuser logged in on Firefox (or similar), so that you can see how the site behaves for both kinds of users.

### Type checks

Running type checks with mypy:

    $ mypy weather_data_api

### Test coverage

To run the tests, check your test coverage, and generate an HTML coverage report:

    $ coverage run -m pytest
    $ coverage html
    $ open htmlcov/index.html

#### Running tests with pytest

    $ pytest

### Live reloading and Sass CSS compilation

Moved to [Live reloading and SASS compilation](https://cookiecutter-django.readthedocs.io/en/latest/2-local-development/developing-locally.html#using-webpack-or-gulp).

## Deployment

The following details how to deploy this application.

### Docker

See detailed [cookiecutter-django Docker documentation](https://cookiecutter-django.readthedocs.io/en/latest/3-deployment/deployment-with-docker.html).
