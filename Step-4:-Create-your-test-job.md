You can now use the Salesforce DX enabled environment to run your SFDX based workflow - for example a test.

Again, there's a section where you can define a specific container configuration for your job. We choose to use the default, but it can be configured differently.

&nbsp;&nbsp;&nbsp;&nbsp;`tests:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`machine: true`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`steps:`\

Now, we checkout the code from our repo (it's not there automatically) and tell Circle to load the persisted workspace with SFDX installed and restore our cache.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- checkout`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- attach_workspace:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`at: ~/`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- restore_cache:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`keys:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- sfdx-$CIRCLE_BUILD_NUM`\

Finally, we have to update the PATH environment variable so that the container knows what we're about to do when we call `sfdx`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- run:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name: Update PATH and Define Environment Variable at Runtime`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`command: echo 'export PATH=/home/circleci/sfdx/bin:$PATH' >> $BASH_ENV`\

The test step itself is fairly simple: We create a scratch org, push the source, run the tests and delete the org.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- run:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name: Create a fresh scratch org`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`command: sfdx force:org:create -f config/project-scratch-def.json -a testOrg -s`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- run:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name: Push source and run tests`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`command: |`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sfdx force:source:push -u testOrg`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sfdx force:apex:test:run -u testOrg -l RunLocalTests -r human -w 10 -c`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- run:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name: Teardown`\ 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`command: sfdx force:org:delete -p -u testOrg`\

In the teardown section, you could add persistence for your test results if you want to create a build log. For that, attach your artefact storage (it can be text based or a database etc.) and persist your artefacts.