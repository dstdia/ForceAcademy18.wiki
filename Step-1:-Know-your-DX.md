To automate your scripts, you'll need to have some DX skills at hand. To run commands automatically, you should prepare and test them automatically.

Do you remember how to connect to a dev hub?
`sfdx force:auth:web:login --setalias <alias> ---setdefaultdevhubusername `

And how to connect to another org that is neither dev hub nor scratch?

...quite the same:
`sfdx force:auth:web:login --setalias <alias>`

But that won't work if you want to automate it. Do you know how to login to an org without surfacing the login window?

`sfdx force:auth:jwt:grant --clientid <connected app consumerkey> --jwtkeyfile <key file> --username <target username> --setalias deploytarget`

... yes, that's the JWT flow for example.

Create a scratch org from a definition file:
`sfdx force:org:create -f <path to defition> <-a AliasName> <-s to set as standard>`

Push your sources to the org:
`sfdx force:source:push -u Username `
`sfdx force:source:push -u Org-Alias`

*Run all local Apex tests:*
`sfdx force:apex:test:run -u testOrg -l RunLocalTests -r human -w 10 -c`

*Convert your DX source to a Metadata bundle:*
`sfdx force:source:convert -d targetDirectory`

*Deploy unpackaged sources:*
`sfdx force:mdapi:deploy -d sourceDirectory -k -u targetOrgUserNameOrAlias -l RunLocalTests -w <waittime>`

Hit the documentation and find out about other commands you might want to automate:
* Install and run Lightning testing service
* Create and/or install packages