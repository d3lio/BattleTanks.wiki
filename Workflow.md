This section descibes the workflow of the project.

#### Branches

The project consists of two main branches, `master` and `dev`.

The `master` branch contains only working builds with finished features ready for the public. Most commonly builds after successful milestones.

The `dev` branch contains any fully or partially complete features not meant to be released to the public quite yet, but do compile and run and have passed a code review.

#### Working on an issue

There are a few steps to follow when working on an open issue:
- Create a corresponding branch, develop on it and push it to the repo.  
- The branch has to pass a code review by a contributor.  
- After receiving a green light, merge the branch to `dev` and leave the branch in the repo.  
- When an issue finalizes a stable build, merge (fast forward) the dev branch to the `master`.  
- After the stable build is pushed to master, delete all branches related to the build. Most likely these branches will be associated to a milestone describing the build.

#### Label system

We have 3 types of labes for our tasks:
* The **A**-labels stands for **area** of application
* The **S**-labels stands for task **status**
* The **T**-labels stands for task **type**

Each task should not have more than one of each label type.
