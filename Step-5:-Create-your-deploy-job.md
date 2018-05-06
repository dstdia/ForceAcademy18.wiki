Finally, you may want to automatically deploy successful builds. The first part of the job is quite the same as in the steps before:

&nbsp;&nbsp;&nbsp;&nbsp;`tests:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`machine: true`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`steps:`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- checkout`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- attach_workspace:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`at: ~/`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- restore_cache:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`keys:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- sfdx-$CIRCLE_BUILD_NUM`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- run:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name: Update PATH and Define Environment Variable at Runtime`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`command: echo 'export PATH=/home/circleci/sfdx/bin:$PATH' >> $BASH_ENV`

We will now have to convert the source from the SFDX source format into an unpackaged metadata bundle with a manifest file so that we can run a Metadata API deployment:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- run:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name: Convert SFDX source to Metadata Bundle`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`command: sfdx force:source:convert -d src-$CIRCLE_BUILD_NUM`\

Finally, we run a deployment through the Metadata API and run all local tests to validate our deployment.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- run:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name: Deploy Metadata Bundle to target org`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`command: |`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sfdx force:mdapi:deploy -u deploytarget -d src-$CIRCLE_BUILD_NUM -l RunLocalTests -w 10`\

Note that for all operations that will take longer, we should define wait times so that the build job will actually wait for the results of the job before moving on.

Again, you may wish to store the results of these steps into your artefact storage. If you do so, you should add a teardown job to your workflow so that you can handle these artefacts.