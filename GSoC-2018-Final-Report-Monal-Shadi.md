### Project Overview
Infrastructure and Automation Web aimed at automating processes of Systers Open Source and enhancing the quality of the projects. Apart from this it also aimed to develop consistent coding standards across all python repos. Under this project, automated builds and various integration were completed including selenium and flake8 to enhance the code quality.

### Technologies Used
1. Backend - Python-Django
2. Automation tool: Selenium
3. Testing framework: Django unit testing with selenium
4. Linting tool: flake8



### Project Goals
1. Automated builds.
2. Increase code coverage to 90%+.
3. Complete automated tests.
4. Standardize coding guidelines.

### Accomplishments
1.  Initiating automated builds in green stage.
2.  Integration of selenium on automated build.
3.  Setup and configuration of geckodriver on the same to make selenium work.
4.  Increasing test coverage to from initial 42% to stable 97% with introduction of 270+ test cases.
5.  Testing all fields be it mandatory or non-mandatory as per models.
6.  Headless execution of automated tests by default.
7.  Using high values for invalid IDs for cases needing such IDs.
8.  Implementing full clean checks on all fields separately.
9.  Ensuring stability of tests.
10. Checks on time in shift form.
11. Creation of models with non-empty values for valid use cases.
12. Fixing errors from python version bump.
13. Beautifying logs by removing debug print statements.
14. Better representation of structured data by using dictionaries instead of lists.
15. Integration of flake8 lint tool on automated builds.
16. Adding consistency in line endings, using LF as consistent across whole code.
17. Standardizing python guidelines, enforcing the same in VMS an extent.
18. Postorius update from the original mailman project and reflecting systers guidelines in the same.
19. Documentation includes design document for the structure of automated tests, failing tests and a tutorial to explain automated testing to a beginner.


**Find my work** :

1. **[VMS](https://github.com/systers/vms/pulls?q=is%3Apr+author%3AMonal5031+label%3A%22Program%3A+GSoC%22)**
2. **[DevEnvironments](https://github.com/systers/DevEnvironments/pull/6)**
3. **[postorius](https://github.com/systers/postorius/pulls?utf8=%E2%9C%93&q=+is%3Apr+author%3AMonal5031+)**

**Weekly Reports [here](https://github.com/systers/vms/wiki/GSoC-2018-Monal-Shadi)**
**Blogs [here](https://medium.com/@monalshadi)**

## Future Development Opportunities
1. Adding consistency in design structure of automated tests.
2. Enforcing current guidelines.
3. Automated linting abilities.
4. Containerizing the automated builds.
5. Automating flake8 checks on the staged code.
6. Improving code coverage to 100% by fixing failing tests.


## Challenges
1. Working on legacy code.
2. Work dependency.
3. Demo presentation, blogs and documentation.

## Related Documentation.
These are all the documentation which was made during GSoC, might be needed in future.

1. Python guideline draft: [link](https://docs.google.com/document/d/1Nnf2e-x_ylIdH5H0PVRpOexHywyDX6LgsWy4mtVjPyY/edit?usp=sharing)
2. Formatted python guideline: [link](https://github.com/systers/DevEnvironments/blob/develop/python-guidelines/guideline.md)
3. Standard Setup config: [link](https://gist.github.com/Monal5031/5dc5f546ef5c6ac3eb1643edd0cc334d)
4. Original flake8 log before changes: [link](https://gist.github.com/Monal5031/616865b697e123351c231bdc7950a0db)
5. Script for changing the line endings from CRLF to LF: [link](https://gist.github.com/Monal5031/85b94de036369e0676e8e5b1646cef6d)
6. Automated testing design document: [link](https://github.com/systers/vms/blob/develop/aut_docs/Design_Document.md)
7. Automated testing failing tests: [link](https://github.com/systers/vms/blob/develop/aut_docs/Documented_Failures.md)
8. Automated testing tutorial: [link](https://github.com/systers/vms/blob/develop/aut_docs/Tutorial.md)