To automate your scripts, you'll need to have some DX skills at hand. To run commands automatically, you should prepare and test them automatically.

### Connect to a dev hub
`sfdx force:auth:web:login --setalias <alias> ---setdefaultdevhubusername `

### connect to an org that is neither dev hub nor scratch
`sfdx force:auth:web:login --setalias <alias>`

### Login to an org without surfacing the login window?

`sfdx force:auth:jwt:grant --clientid <connected app consumerkey> --jwtkeyfile <key file> --username <target username> --setalias deploytarget`

See [the SFDX documentation on authorizing an org with a JWT token flow](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_auth_key_and_cert.htm)

### Create a scratch org from a definition file:
`sfdx force:org:create -f <path to defition> <-a AliasName> <-s to set as standard>`

### Push your sources to the org:
`sfdx force:source:push -u Username `
`sfdx force:source:push -u Org-Alias`

### Run all local Apex tests:
`sfdx force:apex:test:run -u testOrg -l RunLocalTests -r human -w 10 -c`

### Convert your DX source to a Metadata bundle:
`sfdx force:source:convert -d targetDirectory`

### Deploy unpackaged sources:
`sfdx force:mdapi:deploy -d sourceDirectory -k -u targetOrgUserNameOrAlias -l RunLocalTests -w <waittime>`

Hit the documentation and find out about other commands you might want to automate:
* Install and run Lightning testing service
* Create and/or install packages
[SFDX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/)