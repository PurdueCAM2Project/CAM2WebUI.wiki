This page will walk you through some guides on building the selenium test environment.

## Install Selenium 

Selenium automates browsers. It is for automating web applications for testing purposes. Details of selenium web driver can be found at [Selenium HQ](http://www.seleniumhq.org/)

### Download Python Selenium Webdriver

If you have pip on your system, you can simply install or upgrade the Python bindings:

```
pip install -U selenium
```

Alternately, you can download the source distribution from PyPI [Selenium PYPI](https://pypi.python.org/pypi/selenium), unarchive it, and run:

```
python setup.py install
```

Note: both of the methods described above install selenium as a system-wide package That will require administrative/root access to their machine.


### Download Firfox/Chrome driver

Selenium requires a driver to interface with the chosen browser. Firefox, for example, requires geckodriver, which needs to be installed before the below examples can be run. Make sure it’s in your PATH, e. g., place it in /usr/bin or /usr/local/bin.

