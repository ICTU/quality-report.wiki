1. Make sure you have a Github account (mandatory for ICTU employees, but a good idea for everyone: turn on two-factor authentication).

1. Install [Python](https://www.python.org/) >= 3.6

1. Install [Node](https://nodejs.org/en/)

1. Recommended: install an IDE, e.g. [PyCharm](https://www.jetbrains.com/pycharm/)

1. Clone HQ: `clone https://github.com/ICTU/quality-report.git`

1. Install the HQ Python (backend) dependencies:
    - `cd backend`
    - `pip3 install -r requirements.txt`

1. Run the backend unit tests (still in the backend folder):
    - `python3 ./tests/run_unittest.py`

1. Run the integration tests (still in the backend folder):
    - `python3 ./tests/run_integrationtests.py`

1. Install the HQ Javascript (frontend) dependencies:
    - `cd ../frontend`
    - `npm install`

1. Build the frontend and run the unit tests:
   - `npm run build`
   - `npm run test`

1. To run frontend unit tests continuously, while developing, run:
   - `npm run watch`

If you are developing on Windows, running frontend unit test will not work! You can overcome this by using the Windows Subsystem for Linux, see [[How to run frontend unit tests on Windows 10]].
