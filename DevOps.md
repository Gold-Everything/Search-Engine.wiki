# DevOps Tooling, Philosophy, and whatever else

## Testing Frameworks

### [Pytest](https://docs.pytest.org/en/latest/getting-started.html#run-multiple-tests)

Unit testing library

## Dependency Management

### [Pipenv](https://github.com/pypa/pipenv)

If you're familiar with `node_modules` and `package.json`, we're looking for the Python solution to this problem. Pipenv solves this problem by having the files `Pipfile` and `Pipfile.lock`.

We have a project we need to be able to share to other people and ensure it runs like how we committed it. Pip installs packages globally, not to a project. While there is a [convention for using Pip](https://pip.pypa.io/en/stable/user_guide/#requirements-files) to achieve some form of dependency management (e.g. requirements.txt), Pipenv allows for a cleaner and more reliable workflow. It utilizes [virtualenv](https://virtualenv.pypa.io/en/latest/) which is a way to "containerize" a Python project so it includes all the relevant dependencies. Pipenv encompasses this and some other technologies to bring a more friendly and high level interface similar to Pip.

Relevant documentation I found helpful

[Pipenv guide](https://realpython.com/pipenv-guide/)

[Virtualenv documentation](https://docs.python-guide.org/dev/virtualenvs/)

[Another Pipenv tutorial](https://pipenv-fork.readthedocs.io/en/latest/)

### Workflow for this tool

Instead of doing `pip install <pkg>` you're generally going to want to do `pipenv install <pkg>`

`pipenv install` will install the package in the python virtual environment by default.

`pipenv run [usual python command here]` will run the python command inside the virtual environment.

If you want to continue having the dependencies locally installed, i.e. not in the virtual environment

`pipenv install --system` will locally install all the dependencies from `pipfile.lock`

( It took forever to figure this out. Relevant links:
[Docs](https://pipenv.readthedocs.io/en/latest/advanced/#deploying-system-dependencies),
[Github issue](https://github.com/pypa/pipenv/issues/3383) )

## Continuous Integration (CI):

### [TravisCI](https://docs.travis-ci.com/user/for-beginners/)

## Error Reporting:

### [Sentry](https://docs.sentry.io/)

## Configuration:

### [Python-dotenv](https://pypi.org/project/python-dotenv/#installation)

.env specifies all the environment variables for the Python instance