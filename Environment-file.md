Each environment (Prod, QA, Test, Dev, account, etc.) needs it's own environment file.  The simplest file just contains the name of the environment, it's version, and what regions its valid for.

## Example
```
{
  "EnvName" : "Account",
  "EnvVersion" : "a",

  "EnvRegions" : [
    {
      "Id" : "us-east-1",
      "Name" : "USEast1"
    },
    {
      "Id" : "us-west-2",
      "Name" : "USWest2"
    }
  ]
}
```