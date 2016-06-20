![black rhino](http://www.co-georg.de/images/black_rhino_logo.jpg) **BLACK RHINO**

This is the new repository for **black_rhino** and takes over from [Sourceforge](http://sourceforge.net/projects/oxblackrhino/?source=directory) as of 2015-11-07.

This new repository aims at a complete overhaul in terms of code for an agent-based model, it is implemented from the very basics to provide greater clarity and quality.

In particular it is based on an abstract framework for economic agent-based models found in [abm_template](https://github.com/cogeorg/abm_template) which means it is very modular, and that it is possible to interchange parts of the models without too much overhead, as the interface should remain the same due to the constraints of the abstract classes within abm_template.

The **master** branch is the default basis to be used as a stepping stone for future agent-based models, and should be the default branch for new users to look at and use.

**Mika** is the branch aimed at a model of the financial system, particularly interested in modelling the interbank lending and common portfolios networks. The main branch is the base for a financial model, and is aimed to be the base for further models.

**old_rhino** contains the previous version of the model, still available in Sourceforge, but is considered a legacy version and no longer supported.

This Wiki page contains documentation, that mainly deals with the master branch, but should also be useful for other branches, excluding the legacy old_rhino branch. See below and the sidebar for the table of contents.

[__INSTALLATION__](https://github.com/cogeorg/black_rhino/wiki/1.-Installation)

[__FOLDER STRUCTURE__](https://github.com/cogeorg/black_rhino/wiki/2.-Folder-structure)

[__INSTRUCTIONS__](https://github.com/cogeorg/black_rhino/wiki/3.-Instructions)

[__Introduction__](https://github.com/cogeorg/black_rhino/wiki/3.1-Introduction)

[__Using black_rhino__](https://github.com/cogeorg/black_rhino/wiki/3.2-Using-black_rhino)

[__The Internal Organisation of black_rhino__](https://github.com/cogeorg/black_rhino/wiki/3.3-Internal-organisation)

[__Optimisation within black_rhino__]()

__Test Your Code__

One of the most critical steps in developing extensions and modifications to black_rhino is writing tests. Typically, a researcher will try to avoid this "unecessary" step in the code development as no "new" results are being produced. New modifications to the code will only be accepted, however, if they are properly tested to ensure the integrity of the code. There are two types of tests: (extended) unit tests, and simulation tests. While unit tests ensure the proper functioning of a small piece of code, simulation tests are larger tests that simulate extreme economic conditions. The behavior and economic interpretation of the observables and hence the economic transmission channels of the model can be understood in these extreme situations.

Writing a number of unit tests serves two purposes and its relevance cannot be underestimated. First of all, only proper unit testing can ensure that the code does exactly what it is supposed to do. It will save you a lot of time later on if you write your test at the same time you write a modification and extension to black_rhino. Unit tests should be written frequently for smaller parts of codes and once these parts are individually tested, also for larger parts. The other important reason for using unit tests is that they guarantee that a routine (a method or a larger part of code) do exactly the same when they are refactorized. This becomes relevant if you refactorize for instance the interbank lending routines for higher speed (this is the innermost loop, where the simulation spends most of the time).

black_rhino has a separate program called ./black_rhino_tests.py that is used to execute individual tests. Useful example data is provided in the directory tests/. In tests/ a number of test files for different parts of the code (classes) is already provided. Of course, there could always be more tests and with future revisions of black_rhino further tests will be provided.



**Please note:** black_rhino is published under the GNU GPL v3. If you are unsure about the implications, check the website of the Free Software Foundations.