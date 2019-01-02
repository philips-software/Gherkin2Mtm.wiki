It is a command line utility which can be triggered with the following command line and switches

`Gherkin2Mtm.exe --server <serverurl> --project <name of the project> --personalAccessToken <pat> --area <area path> --featuresPath <path to feature files>`

- **server/t:** The URL of the either TFS or Azure DevOps - _**Required**_
- **project/p:** Name of the project to which the Gherkins are to be published - _**Required**_
- **creds/c:** username:password@domain - _**Optional**_
- **personalAccessToken/a** the required personal access token - _**Optional**_ But missing either this or the creds option, falls back to NT authentication
- **area/h** area path that every test case belongs to - _**Optional**_
- **featuresPath/f** path to feature files, which is an input and can be mentioned in 3 ways - _**Required**_
	- path to a single file
    - path to a folder
    - multiple file paths separated by a semi-colon  