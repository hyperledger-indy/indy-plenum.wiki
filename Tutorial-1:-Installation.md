**To use Zeno, follow below installation instructions to setup CLI environment on your machine**

Async Byzantine Fault Tolerant Protocol

ABFT makes extensive use of advance concepts of Python, and as such, requires Python version 3.5.0 or later.

***

**Setup a virtual environment**

`pip install virtualenv`

**Using virtual environment for Zeno**

`virtualenv -p /usr/bin/python3.5 virtual-zeno`

**Activate your virtual environment**

`source virtual-zeno/bin/activate`

**Clone the repo**

`Repo clone link` <b>(add a link here)</b>

**After cloning the repo, from the root directory of the repo, install it**

`pip install -e .`

**From here, you can play with the command-line interface**

`python -m abft.cli or ./cli`

**Or you can run the tests**

`python -m abft.test`