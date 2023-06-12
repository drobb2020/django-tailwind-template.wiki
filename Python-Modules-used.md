This project was built with the very latest version of Django. This means this code should be valid for a year or so. I install the following packages with these two commands:

pip install django-extensions
Issuing this one command also installed Django 4.2.2 along with the Django dependencies

pip install flake8 flake8-django black ruff
I use flake8 and black as my default linter and formatter. I have recently been adding ruff as Visual Studio Code suggested using it. It basically duplicates the linting provided by flake8

You will see in the project files a configuration file for flake8, and one for ruff. This helps control the amount of noise that linter can generate.