## Installing Coverage
- Use "pip install coverage".

## Setting Up Testing Environment
- Make sure that a __init__.py file is located INSIDE your test folder.
- Create a test file for each component (ex: test_views.py).
- Create a class from django.test.TestCase (ex: class testClass(django.test.TestCase)).
- Make to create a test method, its name MUST start by 'test' (ex: def test_something(self))

## Running Tests & Generating Reports using Coverage 
- To run the tests, use "coverage run manage.py test -v 2" (note that manage.py might be in a different folder).
- To generate a report, use "coverage report". It will show the percentage of statements covered by tests.
- To have a more in-depth coverage report, use "coverage html", navigate to the index.html file and click on the file that you wish to test. It will highlight the statements that require testing. 