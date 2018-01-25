[Final Report](#final-report)  

Wiki Page for description of GSOC work for Systers Volunteer Management System

***

As a part of GSOC 2016, the following problems have been tackled for automated testing for VMS -
* Reducing and managing dependency on UI elements - Earlier, the tests were extremely brittle. Any single change in UI required several changes in the tests themselves
* Reducing time and duplication for tests - The tests reused very little parts of code and data. When they were run on the local machine, they also took up a lot of time (approx. 1.25 hrs)
* Continuous monitoring for changes in VMS - Since the tests were in a different repository, they were no longer up to date with the changes in VMS over the last one year. Also, they weren't run against each proposed change to the project
* No database checks were present
* There were many situations and cases which were untested in both unit and functional tests

## Links:

For submission purpose, systers automated testing repository has been used while all the actual changes have been made to the main VMS repository. Code has been merged to the automated testing repository only once it has been reviewed for VMS.

* Submissions to automated testing repository - [Code Samples Folder](https://github.com/systers/automated-testing/tree/develop/PortalVMSTests), [PR list](https://github.com/systers/automated-testing/pulls?utf8=%E2%9C%93&q=is%3Apr%20author%3Asmarshy), [authored commits](https://github.com/systers/automated-testing/commits/develop?author=smarshy)
* Weekly status reports and blogs - [Doku profile](http://systers.org/systers-dev/doku.php/vatsala_swaroop)
* Blog -[here](https://smarshypants.wordpress.com/)
* [Proposal](https://docs.google.com/document/d/1URRx6tAzpvlqYQOnXExJ9HnQ1syTP5I0JEXGD5HsCwo/edit)  


## Completed tasks:

| Tasks                                          | Related Issue/PR in VMS| Status|
|----------------------------------------------------------|:------------------:|:-------: |
| Added automated tests to vms and synced them as per latest code |  [PR-315](https://github.com/systers/vms/pull/315)| Merged| 
| Integrated VMS with Travis | [Issue-140](https://github.com/systers/vms/issues/140), [PR-332](https://github.com/systers/vms/pull/332), [PR-334](https://github.com/systers/vms/pull/334), [343](https://github.com/systers/vms/pull/343)| Merged|
| Reported new bugs in vms | [Issue-325](https://github.com/systers/vms/issues/325), [Issue-326](https://github.com/systers/vms/issues/326), [Issue-327](https://github.com/systers/vms/issues/327), [Issue-336](https://github.com/systers/vms/issues/336), [Issue-337](https://github.com/systers/vms/issues/337), [Issue-340](https://github.com/systers/vms/issues/340), [Issue-345](https://github.com/systers/vms/issues/345), [Issue-350](https://github.com/systers/vms/issues/350)| N/A|
| Increased test coverage via functional tests | [Issue-346](https://github.com/systers/vms/issues/346), [PR-347](https://github.com/systers/vms/pull/347), [PR-335](https://github.com/systers/vms/pull/335), [PR-357](https://github.com/systers/vms/pull/357)| Merged|
| Minor changes to configure coverage for vms | [PR-348](https://github.com/systers/vms/pull/348), [PR-353](https://github.com/systers/vms/pull/353)| Merged|
| Reduced time, duplication for unit tests | [Issue-344](https://github.com/systers/vms/issues/344), [Issue-369](https://github.com/systers/vms/issues/369), [PR-356](https://github.com/systers/vms/pull/356), [PR-339](https://github.com/systers/vms/pull/339)| Merged|
| Increased test coverage via unit tests | [Issue-346](https://github.com/systers/vms/issues/346), [PR-358](https://github.com/systers/vms/pull/358), [PR-360](https://github.com/systers/vms/pull/360)| Merged|
| Reduced time, duplication for selenium tests | [Issue-369](https://github.com/systers/vms/issues/369), [PR-370](https://github.com/systers/vms/pull/370) | Merged|
| Migrated entire test architecture to POM | [Issue-369](https://github.com/systers/vms/issues/369), [Issue-376](https://github.com/systers/vms/issues/376), [PR-375](https://github.com/systers/vms/pull/375) | Merged|
| Added Database checks for CRUD operations | [PR-380](https://github.com/systers/vms/pull/380) | Merged|
| Documentation | [PR-378](https://github.com/systers/vms/pull/378)| Merged|

## Results/ Summary
* Migrated entire selenium test architecture of around 115 tests to follow page object model design, thus increasing scalibility and ease of maintenance for the system

* Refactored existing 167 tests to increase re usability and observed following approximate reductions: 

| Test Type | Time| Duplication| Database objects|
|---------------|:-------:|:-------: |:-------: |
|Selenium|41%|30%|N/A|
|Unit|50%|50%|74%|

* Increased test coverage to 83% by fixing errors in initial 76 tests, adding 45 new selenium tests, extending 22 unit tests and adding database checks to 64 tests
* Setup Travis and local Browserstack integration for vms

Detailed documents recording reductions - [unit](https://docs.google.com/spreadsheets/d/1UZgyiU292uWTiriv9kMA2B8uFwF0hu5gX7EF_xV5jDk/edit?usp=sharing) and [selenium](https://docs.google.com/spreadsheets/d/1srHVtKDA8x74uqoL6tNMvN5apaZjuvAflMg84oPgHzA/edit?usp=sharing)

## Guide to Work Continuation:
* Local Browserstack integration has been setup for my fork of VMS using username and local access key for my account. For the main project, these need to be updated to use the Systers account. Also, the desired capabilities need to be updated as per requirements and the results of the tests need to be recorded. If these tests are to be run automatically, Browserstack needs to be integrated with travis.
* Coverage report needs to be inspected to find out which lines are being missed and then tests should be expanded to address relevant lines.

# Final Report

### Overview
Systers Volunteer Management System is in a state of active development, with frequent contributions from new sources. However there was no testing system in place to monitor the changes being proposed to the project.
The existing tests were housed in a different repository, brittle in nature, required significant amount of changes to follow up even a minute change in the UI and took up a lot of time to execute.

Along with these, there was a need to increase test coverage and variety (unit, functional, database) in general and to integrate the framework with tools like travis and browserstack.

### Accomplishments
I completed the following tasks as per what I had initially proposed - 
* Fixed and updated all tests as per the changes done in VMS over the past year
* Integrated tests with  travis
* Increased coverage and variety for tests
* Found new bugs in the project
* Analyzed and made a list of all possible missing tests
* Added new selenium functional tests
* Extended existing unit tests and added new ones
* Added new database checks to tests
* Setup local integration of test with browserstack  

Apart from these, I worked on the following additional features as I felt they were crucial enhancements -
* Migrated entire test architecture to follow page object model design
* Reduced time and duplication for tests

Detailed work with links to PR list, weekly reports, blogs and more - Completed features

### Challenges
* Integrating tests with VMS and travis. They were in a different repository and hadn't been updated with the changes over the past year
* Redesigning the test architecture after around 160 tests had already been written. I had to identify all possible bits of reusable code as well as data, break all existing pages into elements, rewrite all the tests to use those new elements and take care that I do not break the tests or forget some, while migrating the entire system. Also, there wasn't a lot of documentation and tutorials available for tests in python conforming to page object model design
* Catching upto proposed timelines as I also became busy with a few tasks which I hadn't initially proposed
* Hunting for test situations which hadn't been covered across unit and selenium functional tests
### Take-Aways
* Learnt about design patterns and how to incorporate them effectively
* Learnt more about testing frameworks, Django's internal testing support and in great depth about selenium webdriver
* Familiarized myself with  new tools - Travis, Coverage and Browserstack. I hadn't worked with any of these before
* Working with amazing mentors and contributing to open source
* Making new friends
* Tremendous boost in confidence

### Questions
1. How was the experience with Systers Org in GSOC 2016?
- Enjoyable and really enriching. I have written more about it below

2. Was the time plan unmanageable? Did the project make you spend more hours than expected?
- No, what I had initially proposed did not take up a lot of time. I had sort of a clear approach for the proposed tasks. However, it was the additional stuff that demanded significant time, effort and research on my part.

3. What all did you learn? 
- Loads of technical stuff. I have mentioned these in takeaways.

4. Why did you choose this project?
- I had never worked with automated testing before and was largely unaware of the practices involved. I felt this was a good opportunity to learn. Also, I applied for VMS in specific as I understood the importance of the project in itself and the urgent need to test it as it is being actively developed.

5. The things that you would like to change in the next round to make it better? 
-  Initially, mentors for many projects were unclear and they were getting shuffled, which was causing a bit of confusion. Also, we had just one hangout session with other students working on automated testing and their mentors. More sessions (say on a monthly basis) with all fellow students and mentors would be really cool. It gives a great platform to connect, update each other about the work done and discuss ideas/common doubts etc.

6. Would you like to mentor in GCI'16? 
- Definitely! I look forward to staying involved with the project

7. What would you like to advice next year mentees?
- Explore projects as per your interests and start early. Try to contribute as many patches as you can but without compromising on their quality. Also, be honest about your commitments and interact with your mentors regularly. Do not shy away from asking for help if you are stuck.

8. What were the things that you didn’t like about your mentor(s)?
- I had a rather good experience, so can't add much here. I think though that having multiple mentors helped and in future too, it might be better to assign 2-3 mentors per student.
  

### Overall Experience
My experience with Systers began before the GSOC period itself, as a contributor to the development of the Volunteer Management System. Before I got involved with VMS, I neither knew what Django or selenium webdriver was. Also, as a newbie to open source I was unfamiliar with git and it was via contributions to VMS that I became more comfortable with version control. The contribution and application phase itself had helped me learn a lot and the entire summer that followed was just an icing on the cake. 

I could not have done this without the support of my mentors - Tapasweni Pathak and Nidhi Makhijani. Thank you for keeping me motivated and guiding me all along! I intend and hope to stay involved with the project and help newcomers the same way I was supported.