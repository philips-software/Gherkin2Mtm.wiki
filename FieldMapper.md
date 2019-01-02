**FieldMapper.xml** is the place where the mapping between test case fields and scenario tags is defined. Every project should be equipped with this file. Any tags other than those supplied thru this, excluding @Manual and @MTMID, will be added to the Tags field of the test case. It is the collection of **TestCaseField** tags which will be defined inside **Fields**. A typical test case field will look like the below

```
<TestCaseField>
    <Name>SRS</Name>
    <Tag>SRS</Tag>
    <Required>true</Required>
    <AllowMultiple>false</AllowMultiple>
    <Prefix>somePrefix\</Prefix>
</TestCaseField>
```

_**Name**_  - Is the name of the test case field, which should get the value of the tag, decorated on the corresponding scenario

_**Tag**_  - Is the name of the tag, decorated on the corresponding Gherkin scenario of a test case, in the form <Tag>:<value>

_**Required**_ - It can be either true or false. If true, should exist on every manual scenario (a scenario with the tag, @Manual)

_**AllowMultiple**_ - If gets the value, true, all the similar tags on the corresponding manual scenario be concatenated together to form the value of the field

_**Prefix**_ - Certain fields need a standard prefix to be used for every test case. The value of this will be used for such fields
