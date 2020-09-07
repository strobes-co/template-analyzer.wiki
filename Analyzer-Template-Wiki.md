# Analyzer Template
This Analyzer template is created to be followed by all the standalone analyzers, It creates consistency & a common format for code.

**Common Tech Used for Analyzers**
* python >= 3.6
* Docker
* GRPC Proto

***

### Setup
Setup will help you in creating an environment for development of an analyzer

**Required Softwares**
* [Docker ](https://docs.docker.com/docker-for-windows/install/) (setup linux based containers)
* [Visual Studio Code ](https://code.visualstudio.com/), Use mypy or flake8 for linting 
* [Git](https://git-scm.com/)

**Note:** You need strobes organization access to start development

**Setting up your development environment**

Follow the following steps to setup

1. Configure git and create a private repo in strobes organization as (analyzer_name)-analyzer
2. While creating the repo import [Template Analyzer]() repo as template
3. You are good to start your own analyzer development, keep in mind the coding practices given

***

**Coding/Development practices**
1. Use [PEP 8 -- Style Guide](https://www.python.org/dev/peps/pep-0008/) for code formatting
2. Use [Enums](https://docs.python.org/3/library/enum.html#creating-an-enum) based class which helps us access global reusable variables dynamically rather than using strings.
3. Use Python [classes](https://docs.python.org/3/tutorial/classes.html) whenever you need some functions to be invoked multiple times.
4. Try using python class objects as parameters rather than using dictionaries.
5. Use [Typing](https://docs.python.org/3/library/typing.html#module-typing) module in functions & methods for better readability of code.
6. Use docstrings in classes, methods & functions for an overview on the process being done there.
7. Use of custom exceptions for handling exceptions is encouraged here.
8. Use of [logging](https://docs.python.org/3/library/logging.html) & [traceback](https://docs.python.org/3/library/traceback.html) in exception handling is mandatory, you can use logging for common uses also.
9. You have to create test cases in `test.py` and run it in dockerfile so that the build fails if any testcase fails.

**Folder Structure**

In this section, we will share our project folder structure and explain it.

```
(analyzer_name)-analyzer 
|   .dockerignore
|   .gitignore
|   Dockerfile
|   README.md
|   CHANGELOG.md
|   requirements.txt
|   setup.py
|   test.py
|
|
+---.circleci
|      config.yml
|
+---PackageNameAnalyzer
|      __init__.py
|      __version__.py
|      enums.py
|      exceptions.py
|      input.py
|      logging.py
|      utils.py
|      parser.py
|      
+---output
|      raw.(json/txt/xml)
|      output.json
|
```

* `.circleci\config.yml` contains configuration regarding analyzer which will add analyzer image to strobes private repo automatically from master branch whenever updated.
* `setup.py` to create analyzer as a package which can be used as entrypoint in container and can be used with args
* `requirements.txt` keep all your python library dependencies in here with version specified
* `Dockerfile` should do the following step bby step:
  * Install all the dependecies (python & os) for the project
  * Copy project source in `/usr/src/app` and add it as working directory
  * Run unit testcases of your analyzer
  * Install your analyzer as a package using `python3 setup.py install`
  * Initialize your analyzer as an entrypoint to the image
* `CHANGELOG.md` will keep track of changes and version of the analyzer
* `test.py` should have unit test cases for your code
* `output\raw`: Run the analyzer once before starting to code and keep the raw output for references
* `output\output.json`: One example of analyzer successful execution from your analyzer image
* `PackageNameANalyzer`:
  * `enums.py`: Keep your constants and global variables in here
  * `exceptions.py`: Create your custom exceptions in this file and import them whereever needed
  * `input.py`: Should contain the arguments needed by your analyzer which is parsed using argparse in this file
  * `logging.py`: You can keep it as it is and use it for logging
  * `parser.py`: Converting the raw output of analyzer into desired json should be done here, You have to use _**strobesbuf** proto package_ for strict type checking
  * `utils.py`: Keep your utilities functions in here
  * `(analyzername)_analyzer.py`: Should start the scan by invoking the analyzer through arguments parsed by argparse and send the raw output to the parser to be parsed.
  * `__version__.py`: Keeps track of the current version