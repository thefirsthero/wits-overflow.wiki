 
#### Development

1. For each user story picked up from the sprint backlog, the developer creates a new branch from the main branch.
2. Development then continues as normal on the new user story branch.

#### Pre-Production Testing and Deployment

3. Once the user story development has been completed, the developer creates a new pull request for merging from his branch into the _**pre**_ branch.
4. Another developer then reviews the code and if everything is in order the pull request is then automatically merged into the _**pre**_ branch. \
\
This will then kick off the following automated processes:

    1. Automated testing of the APP and API modules in the repo.
    2. Upload of code coverage report (pre branch) to https://codecov.io/gh/gltch/wits-overflow.
    3. If testing passes, automated database update and deployment of API and APP to _**pre-production**_ environment.
    4. Automated generation of a pre-release set of APK files for the Android application.
    5. _**Pre-production**_ environment is then available for UAT.

#### Production Testing and Deployment

5. Once UAT has been completed successfully, a new pull request is created for merging from the **pre** branch into the **main** branch.
6. Another developer then confirms the pull request into the **main** branch. \
\
This then kicks off the following automated processes:

    1. Second run of automated testing of the APP and API modules in the repo (on the main branch this time).
    2. Upload of code coverage report (main branch) to https://codecov.io/gh/gltch/wits-overflow.
    3. If testing passes, automated database update and deployment of API and APP to **prod** environment.
    4. Automated generation of a release set of APK files for the Android application.
    5. **prod** environment is then available for usage.
