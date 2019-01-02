It takes feature files as an input, process them (checks the validity of the Gherkin, validate field mappings, etc.,) and publish them to the Test Manager.

**Feature Files**
* Every scenario should be tagged @Manual to be able to be published as a test case. Only the scenarios with this tag will be part of the syncing process and others are ignored.
* Every scenario of a feature is to have the tags matching their definition thru FieldMapper.xml 

**Process**
* Validates the Gherkin
* Validates the existence of a field as defined thru, the FieldMapper.xml
* Checks the mandatory requirement of a particular tag as defined thru, the FieldMapper.xml
* Concatenates multiple copies of the same tag on a scenario as defined thru, the FieldMapper.xml
* Upon the successful first publish, the tool adds a tag, @MTMID to every @Manual scenario and saves the file. This tag, @MTMID, which is the id of the Test Case, will act as a link between the Test Case and the Scenario. From then on, it syncs scenario changes to the corresponding test case, identified by the value of the @MTMID. Missing the @MTMID tag or a mismatched id with the Test Manager, assumes a new test case
* All the tags defined thru FieldMapper.xml should be in the form <tag>:<value>
* Adds the hash of the test case to the version field of the test case
* Only the changes be synced so that history of changes are maintained

**Publish**
* A successfully processed test case be published to the Test Manager
* A test case will have the description given for every Gherkin verb of a scenario as a test case step
* Every test case starts with the steps of a background if one exists for a feature
* A parameterized test case is created for a corresponding scenario outline