Welcome to the pycoda wiki!

To continue:
* Record-level factories: for each record, we should:
  * define and set properties (getters / setters)
  * use those properties in a factory
* add `BooleanField` to replace some of the existing record fields
* cleanup of record constructors (we _should_ ~not~ use these anyway: factories use these)
* validators? We do not have these right now:
  * record level: allowed values
  * coda-level: consistency between records, correct order preserved, ...
* coverage reports
* setup script
* cli interface
