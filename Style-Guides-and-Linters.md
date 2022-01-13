The project will primarily follow the [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code and [Django Coding style](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/) for Django-specific parts.

For web languages styling is managed using the [https://prettier.io/](https://prettier.io/).

## Some project-specific guidelines worth mentioning

### Indentation

*   HTML: 2 spaces
    
*   Python, CSS and other code: 4 spaces
    

Please do not use tabs anywhere.

## Tools for checking the code style

HTML, CSS: use [Prettier](https://prettier.io/) (install it to your IDE of choice or run manually)

Python: Run [pycodestyle](https://pypi.org/project/pycodestyle/) and fix manually, or run [autopep8](https://pypi.org/project/autopep8/).

Please keep in mind that these formatters might report/reformat non-issues sometimes so always check the style by skimming through the document yourself, and fix anything strangely formatted. PEP 8 is not The Bible so use common sense as well.