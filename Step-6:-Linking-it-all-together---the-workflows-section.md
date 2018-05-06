Your Circle.cfg has a workflows section that configures the order and dependencies of your jobs.

`workflows:`\
&nbsp;&nbsp;`version: 2`\
&nbsp;&nbsp;`run_build:`|
&nbsp;&nbsp;&nbsp;&nbsp;`jobs:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- setup-dx-environment`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- tests:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`requires:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- setup-dx-environment`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- deploy:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`filters:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`branches:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`only: master`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`requires:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- tests`\

The script is fairly easy to understand:
* whenever the build is triggered
* it will run the **setup-dx-enviroment** job
* it will run the **tests** job, but only if (and after) the setup-dx-enviroment job has been successfully completed.
* if the commit has been made into the master branch of the repo
* * it will run the **deploy** job
* * but only if (and after) the tests job has been successfully completed.

You can create your own combination of jobs 
* deploy to specific sandboxes depending on the branch where a commit or merge has taken place
* build a package from the source and run a number of test installs
* build your code in several orgs of different shapes at the same time
* install and test your package in several orgs of different shapes at the same time 