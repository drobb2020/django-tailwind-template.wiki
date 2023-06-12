I code on a mac, and these are the steps that I use to automate the creation of a virtual environment for all of my Python projects.

1. In .zshrc create a new alias named pvenv. The alias should look something like this:

> `alias pvenv="/opt/homebrew/opt/python@3.11/bin/python3.11 -m venv venv && source venv/bin/activate && pip install --upgrade pip"`

_you may need to modify the path to the pythone3 binary file. I use homebrew with Python 3.11.1, modify your path accordingly._

2. Create a second alias name ae. The command looks like this:

> `alias ae="source venv/bin/activate"`

3. Save the changes to /zshrc, and then run source ~/.zshhrc

4. Navigate to your new Python or Django project folder and in a terminal window type `pvenv`. This will create a folder named venv, it will then activate the environment, and finally upgrade pip if needed.
