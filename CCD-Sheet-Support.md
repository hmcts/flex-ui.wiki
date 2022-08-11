# WIP

The main priority has been to refactor the tool so that others can start using/maintaining it. As of now, it only contains the most common features and there is definately room for improvement/extension. This is also largely tied to ET code, but could be de-coupled with proper domain knowledge

Here's a list of ET config sheets and their support status

Supported| Sheet | Notes
-|-|-
[✓]|AuthorisationCaseEvent|N/A
[✓]|AuthorisationCaseField|N/A
[✓]|CaseEvent|N/A
[✓]|CaseEventToFields|N/A
[✓]|CaseField|N/A
[✓]|Scrubbed|N/A
[✓]|EventToComplexTypes|N/A
-|-|-
[✗]|AuthorisationCaseState|No support for create States
[✗]|AuthorisationCaseType|No support for creating CaseTypes
[✗]|AuthorisationComplexType|No support for creating ComplexTypes / This is unused in ET
[✗]|CaseRoles|Unused in ET
[✗]|CaseType|Not frequently modified in ET
[✗]|CaseTypeTab|Medium Priority
[✗]|ComplexTypes|High Priority
[✗]|Jurisdiction|Not frequently modified in ET
[✗]|SearchCaseResultFields|Unused in ET
[✗]|SearchInputFields|Not frequently modified in ET
[✗]|SearchResultFields|Not frequently modified in ET
[✗]|State|Not frequently modified in ET
[✗]|UserProfile|Unused in ET
[✗]|WorkBasetInputFields|Not frequently modified in ET
[✗]|WorkBasketResultFields|Not frequently modified in ET

# How to add support for a new sheet

+ Mostly in `et/configs.ts` for reading/writing/upserting
+ Requires duplicating code in `et/duplicateCaseField.ts`
+ Requires session support in `session.ts` (maybe look into refactoring this so it doesnt need modifying explicitly?)
+ Add a `createNewTYPE` method in `objects.ts` 
+ Add a compound key record in `constants.ts`