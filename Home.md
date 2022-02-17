Welcome to the paint-comparision wiki!

I'll try to document as much as I can in this wiki. 

The attempt is to be able to quickly iterate on the site as it gets made and allows for future development of other sites. 

:)

Flask (Web Framework): 
[Wiki](https://en.wikipedia.org/wiki/Flask_(web_framework))


How to run website:
* Open Terminal
* Clone Locally: `git clone https://github.com/ab12gu/paint-comparision`
* Install Homebrew. 
* Install Poetry: `brew install poetry`
* Run venv: `poetry shell`
* Install dependencies `poetry install`
* Run: `python3 freezer.py`

NOTE: Build contents location: `./docs`


[Poetry](https://python-poetry.org/) cheat sheet

* Build dependencies located: `pyproject.toml`
* Install dependencies via: `poetry install`
* Get latest versions of the dependencies and to update the poetry.lock file: `poetry update`
* Add a dependency: `poetry add pendulum@^2.0.5`
* Run a venv: `poetry shell`
* Cheatsheet: [github-hyperlink](https://gist.github.com/CarlosDomingues/b88df15749af23a463148bd2c2b9b3fb)
