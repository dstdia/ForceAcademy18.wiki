Our setup job will install the Salesforce DX CLI and create a connection to our dev hub. 

`jobs:`\
&nbsp;&nbsp;&nbsp;&nbsp;`setup-dx-environment:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`machine: true`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`working_directory: ~/ci_app`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`environment:`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- DX_CLI_URL: https://developer.salesforce.com/media/salesforce-cli/sfdx-linux-amd64.tar.xz`

For simplicity, we're using the standard container `machine` - it loads fast and has everything included that we need except Salesforce DX. If you need specific tools, check the Circle CI documentation for machine and docker options.

We set up a working directory (you can choose your own here).

Finally, we set up an environment variable to hold the URL for the Salesforce DX CLI download. There are two ways to define environment variables: 
* inline in your circle.cfg - use to set environment variables from your CI operation or share the variable's content.
* in your project definition in the Circle CI console - use this to store passwords, keys etc that you don't want to have stored publicly in your repo.



