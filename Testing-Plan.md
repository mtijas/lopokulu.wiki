# Scope and approach

Testing will be focused on testing the code and functionalities we write. Some of the testing will eventually test Django’s and Python’s internals, but designing all tests to mainly focus on our own code is essential in ensuring our tests remaining functional after eventually updating dependencies. Our tests will be categorised in layers ranging from automated unit tests to manually implemented acceptance tests as follows.

## Unit testing individual methods and functions

Unit tests will be written for all our functions and methods, and should be built mainly before writing the actual program logic (we practise test driven development). Unit tests for a specific method should be written by the same developer who is going to implement the actual method, and should contain tests for every possible branch inside a method (think of “valid input”, “invalid input”, “None as input”, and what to expect as a result from the method).

Unit tests should be run manually during the development and are run automatically each time anything gets pushed to GitHub. Automated code coverage reports are also generated every time tests get automatically ran.

Example unit test:
```python
def test_price_with_five_digits_allowed(self):
    '''Price with five digits should be allowed'''
    data = self.base_form_data
    data['price'] = 99.999

    form = FillupForm(self.user, data=data)

    self.assertNotIn('price', form.errors)
```

## Integration testing 

Integration tests are mainly written in form of unit tests for test automation, but instead of testing individual methods they test integration between different components. Since we do not want to test Django’s internals we will refrain from testing things like “is this data actually written to that table on database” (those cases are already tested in Django itself). Instead we will test things like “are anonymous users redirected to login page when trying to access protected pages?” (to make sure that we don’t accidentally remove the logged-in check), or “are certain inputs pre-populated correctly in certain cases?”. This would also contain tests like “do certain things get calculated when new fillups are saved?” or “do redirects work as expected?”.

Integration tests should be run manually during the development and are run automatically each time anything gets pushed to GitHub. Automated code coverage reports are also generated every time tests get automatically ran.

Example integration test:
```python
def test_vehicle_is_preselected_on_existing_vehicle_id_test_2(self):
    '''Vehicle should be preselected on url /fillup/<id>, test 2'''
    self.client.login(email='testuser@foo.bar', password='top_secret')
    expected_html = (
        f'''<ul id="id_vehicle">
                <li><label for="id_vehicle_0">
                    <input type="radio" name="vehicle" value="{self.vehicle2.id}" required id="id_vehicle_0">
                    {str(self.vehicle2)}</label>
                </li>
                <li><label for="id_vehicle_1">
                    <input type="radio" name="vehicle" value="{self.vehicle3.id}" required id="id_vehicle_1" checked>
                    {str(self.vehicle3)}</label>
                </li>
            </ul>
        '''
    )

    response = self.client.get(f'/fillup/{self.vehicle3.id}/')

    self.assertEqual(response.status_code, 200)
    self.assertInHTML(expected_html, response.content.decode(), 1)
```

## Systems and acceptance testing

Systems and acceptance testing is done manually during the project. Testing is done against use cases and more refined test cases that can be found at the end of this document. Acceptance testing is also done whenever considering if an issue gets completed, to see if the resolution actually matches the issue description (usually done at sprint review).
Things not tested

* Database connections, as these are tested in Django already. No need to write specific tests for these.
* Most UI elements, as these are prone to change and are not essential to basically anything.
* * Note: visibility of main menu, certain “add fillup” buttons etc. should still be automatically tested.

## Additional testing notes

We deliberately refrain from abstracting most database connections and other Django internals away from our unit tests since this allows us to have our database integrations tested as a side effect from having enough unit and integration tests to all our methods and components. This allows a whole bunch of tests to fail in case of, e.g., a misconfigured model, which in turn prevents the continuous delivery pipeline from running beyond the test phase.

# Environment

## Local test environment

The project has it’s own local development environment built with Docker to make sure that each developer has identical environment. All unit tests and integration tests may be run manually within the environment.

## Automated test environment

All unit and integration tests are automatically run on our Jenkins test server with automated delivery of built development packages (from the branch development) to Docker Hub after each passing test run. Coverage reports are also generated each time tests get automatically ran.
Testing tools

Unit tests and integration tests: [Testing Tools | Django](https://docs.djangoproject.com/en/dev/topics/testing/tools/)

Test automation tool: Jenkins

## Tools not yet in use

Selenium might be beneficial for automating acceptance testing when things get merged from development branch to main branch.

Testing code quality (against PEP 8) would also be beneficial in preventing poorly written code from getting committed to the repository.

# Test cases

We much prefer “code as documentation” so instead of writing individual unit test cases here we just link to the actual tests in our repository. As an additional benefit building tests directly as code allows us to easily automate most of the tests. Individual user stories will have their definition of done directly as a description in Jira to be used as basis for testing those. That said there are a few things to still test manually:

## TC1.1: Refill data main success scenario

**When to test**: at sprint end if work has been done to the fillup form.

**Test equipment**: Apple iPhone 8 or iPhone SE 2, with Safari-based browser.

**Procedure**: Complete UC1 Main success scenario.

### Acceptance criteria:

* Main success scenario completed without errors within 1 minute.
* Not a single curse word was heard during the test.

## TC1.2: Refill data alternative path “one vehicle”

**When to test**: at sprint end if work has been done to the fillup form.

**Test equipment**: Apple iPhone 8 or iPhone SE 2, with Safari-based browser.

**Procedure**: Complete UC1 alternative path “The driver has only one vehicle”.

### Acceptance criteria:

* Alternative path completed without errors within 1 minute.
* Not a single curse word was heard during the test.
* No vehicle selection needed.

## TC1.3: Refill data alternative path “partial fillup”

**When to test**: at sprint end if work has been done to the fillup form.

**Test equipment**: Apple iPhone 8 or iPhone SE 2, with Safari-based browser.

**Procedure**: Complete UC1 alternative path “The tank was not filled-up completely”.

### Acceptance criteria:

* Alternative path completed without errors within 1 minute.
* Not a single curse word was heard during the test.
* The tester is not feeling confused after not seeing the calculated fuel consumption (it’s not possible to calculate consumption from partial fillups). Ask the tester how they feel.

## TC2.1: Review fillups main success scenario

**When to test**: at sprint end if work has been done to the fillup form.

**Test equipment**: Microsoft Edge (Chromium-based version)

**Procedure**: Complete UC2 Main success scenario.

### Acceptance criteria:

* Termination outcome reached.
* Consider text size, amount of white space and overall colours, and report if they don’t match the rest of the site.