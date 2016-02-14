**To play with Zeno, follow the steps below to install it and run the command-line interface on your machine**

Zeno Byzantine Fault Tolerance

Zeno uses async/await coroutines, and therefore, requires Python version 3.5.0 or later. (Let us know if you want to use the protocol on an earlier version of Python, especially if you're willing to contribute to the back-porting effort.)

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