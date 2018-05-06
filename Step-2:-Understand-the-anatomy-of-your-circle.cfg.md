The circle.cfg file orchestrates your CircleCI flow. Check the [complete configuration reference](https://circleci.com/docs/2.0/configuration-reference/) to learn more about all the commands.

A Circle CI *workflow* is an orchestration of one or more **jobs**, each of them consisting of one or more **steps**

There's always one **workflow** and it will define all operations.

Each **job** can, but may not, run independently. To increase build speed, you should design jobs to run in parallel, with only the initial setup to be run before, and the teardown to run after all other build jobs. If one job fails, the rest of the jobs may still complete, but your build will not record as successful. 

To pass on information, test data, test results etc. between job, and even between builds, you can use workspace persistence, caches, and artefact storage.

Each job has one or more **steps**. Steps run consecutively in the same environment and will execute one or more commands. A failing step will cause the job to fail, too.
