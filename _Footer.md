WE Project - Milestone 1

***


1. Introduction: 

After extensive research, we ultimately found an open source legacy system in early February named Eve that we got approved for, although upon further inspection we did not have the correct repository. The main repository had lots of actions already with lots of development. Therefore we decided upon a teammate's recommendation of his SENG360 project called PyMessage. PyMessage is an excellent selection as it was a student built messaging system through python, and it is more exciting to work on an legacy system that was created by students instead of a large company as it is more grounded. The system was an excellent choice as it had no pre-built actions or workflows completed on GitHub. Therefore it was a fresh start at a legacy system that was a working messaging system when active.


***


2. Migration to CI:

The changes we had to make to move it to GitHub Continuous Integration (CI) included writing a build script and unit tests. PyMessage although was working before it was not set up for CI. We had to ensure the CI could run with dependencies without error. As for some of the tests required for CI we needed to include server connection tests. The challenges we faced came from lack of tests and build scripts to prepare for CI. After spending time to write them, the system was able to be set up for CI and PyMessage was a suitable choice for the project.

***


3. CI workflows:

The CI workflows we have setup include Push request/Pull triggered workflows. The workflows are written through our YAML files checked into our repository under workflows. Here are currently three yml files with the first being "pull_triggered" which contains the triggered push/pull from master branch and verifies server connection. The second workflow file "testing-workflow" runs unit tests and in the jobs it installs dependencies and a establishes server connection. The third file "Labeled Trigger" runs the workflow upon a labeled request. The workflow file is our source for CI workflows and we have been continuously adding new activities such as adding more test cases with pytest and installing more dependencies. Our workflow defines the events, jobs and actions organized accordingly. Our workflows jobs run on ubuntu, and are controlled by on: to determine when the workflows will run. 

***

4. CI Change Scenario:

A sample CI scenario walkthrough will follow running app unit tests through a pull. Admin group member attempts to pull a code feature. The workflow 'on:' triggers the workflow event, pulling from the master branch and now the job is triggered. The job requires a runner to run the job and in this case the chosen runner will run on ubuntu as it is our Linux host. Now the runner runs the workflow and all dependencies can be installed to allow for testing. Then the server is ran in a step and the connection is established. The test cases with PyTest now can run as the user intended. Below is the walkthrough of the build and its automatic completion with the yml file attached at the end. 

"Unit testing" workflow to pull unit testing
![1](https://user-images.githubusercontent.com/46111936/155800040-6099152f-18fb-4a30-a43f-58dbb2246a01.png)
Job action
![2](https://user-images.githubusercontent.com/46111936/155800236-71b306ae-0870-4bde-9693-93e2a0b03569.png)
Workflow source code to trigger event and jobs
![3](https://user-images.githubusercontent.com/46111936/155800245-4c0d7026-b08f-4797-90df-04439e646293.png)

***

5. Team work log: 

February 5th: Group meeting for Alejandro Torres-Martinez, Emmanuel Ekanem and Samuel Barrett to decide upon legacy system project. Meeting was from 1pm-3pm. We discussed and compared legacy systems we have researched ourselves. We narrowed our choices down to top 3 systems and will return in a future meeting to decide after more compare/contrast.

February 7th: We met to discuss our final choice and decided upon Eve for our legacy system. Brief meeting before class from 3-3:30.

February 13th: Meeting from 1-3pm to discuss project steps, project work for Eve. We decided upon project roles, and how we would like to approach milestone 1. We decided we would start our individual work that night and return information on the next meeting after midterms.

February 23rd: 1pm meeting and we met with the news we were using the wrong repository, all our actions were unable for use as the real repository was unfit for our legacy system project. There were lots of actions already with lots of development in the main repository so we needed to seek out a new system. We emailed the TA and got approved for the new system PyMessage, a student written system from 360.

February 24th: Met at 11am and began repeating the steps of implementing the tasks and actions we have previously worked on throughout February on Eve to make it fit for our new system “PyMessage” on GitHub. All tasks and actions will be dated from February 24th as seen on the repo under our new legacy system. We worked on and off from 11am to 11pm.

February 25th: Continuous testing from each group member and editing throughout the day.  Link to the github is added on Brightspaces. 
