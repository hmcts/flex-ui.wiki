The main priority has been to refactor the tool so that others can start using/maintaining it. As of now, it only contains the most common features and there is definately room for improvement/extension. 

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
[✓]|ComplexTypes|[Pending PR 27](https://github.com/hmcts/flex-ui/pull/27)
[✓]|CaseTypeTab|[Pending PR 27](https://github.com/hmcts/flex-ui/pull/27) - Basic support only
-|-|-
[✗]|AuthorisationCaseState|No support for create States
[✗]|AuthorisationCaseType|No support for creating CaseTypes
[✗]|AuthorisationComplexType|No support for creating ComplexTypes / This is unused in ET
[✗]|CaseRoles|Unused in ET
[✗]|CaseType|Not frequently modified in ET
[✗]|Jurisdiction|Not frequently modified in ET
[✗]|SearchCaseResultFields|Unused in ET
[✗]|SearchInputFields|Not frequently modified in ET
[✗]|SearchResultFields|Not frequently modified in ET
[✗]|State|Not frequently modified in ET
[✗]|UserProfile|Unused in ET
[✗]|WorkBasetInputFields|Not frequently modified in ET
[✗]|WorkBasketResultFields|Not frequently modified in ET

# Adding support for a new sheet

The tool needs to both be aware of the new sheet and know how to read/write to its location in the relevant repos. There are a number of different places support needs to be added, type checking should catch a lot of these, but some will be less apparent. 

**Note: Steps labelled "ET Only" contain specific instructions for ET but similar functionality will need to be added for team specific environments**

[Example PR (adding ComplexTypes and CaseTypeTab)](https://github.com/hmcts/flex-ui/pull/27)

### Setup types in `types/cdd.ts`

+ Create a new type/interface for the sheet (see EventToComplexType as an example)
  - Use the spreadsheet to create the property keys
  - Try to match types correctly, ie, if a field only accepts "Y" or "N", specifiy `'Y' | 'N'` (as seen with `CaseEvent.ShowSummary`)

+ Create a new enum for the type's keys (see CaseFieldKeys as an example)
  - A useful snippet can be found here for making enums from types [here](https://github.com/hmcts/flex-ui/wiki/Snippets#creating-type-enums)
  - Referencing these in code helps with type safety even though names of these properties should not change
  - Also helps for fields with special characters in the name (like `PreConditionState(s)`, we can use `answers[CaseEventKeys.PreConditionStates]` instead of `answers['PreConditionState(s)']`)

+ Add the type by name onto the `CCDTypes` interface (the property name should be identical to the spreadsheet name)

+ Add the type name into `sheetsObj` 
  - This is a bit of a hack to enable exporting `sheets` as an array of keys of sheets with type checking. The compiler will complain if this step is missed

### Add a compound key set in `constants.ts`

+ Add to COMPOUND_KEYS for the new sheet
  - What makes an instance of the new type unique? (ie, this is "ID" and "ListElementCode" for Scrubbed because two objects cannot the same values for both "ID" and "ListElementCode")

### Logic for duplicating dependant objects from a case field in `et/duplicateCaseField.ts` (ET Only)

When we duplicate a field, we'll need to know how to duplicate types of this new sheet. This is ET specific logic, but we're working under the assumption that everything has a relationship with `CaseField` eventually (ie, `CaseEventToField` references the `CaseField` directly, and `CaseEvent` references `CaseEventToField` which in turn references a `CaseField`)

+ `getObjectsReferencedByCaseFields` returns a type of `ConfigSheets` (an object of ALL CCD sheets). To make the compiler happy, simply returning an empty array is okay, but it's worth putting in the extra effort to work out which objects are needed based on the case field.

### Reading/Writing the JSON file(s) in `et/configs.ts` (ET Only)

This may not be required depending on sheet names. When reading in JSON sheets, `readInCurrentConfig` called `getConfigSheetName` to map a known CCD sheet (defined in CDDTypes earlier) to an actual location on disk. When the name of the JSON file uses the same name as the sheet, lookup should just work, but in the case of `Scrubbed` (where we have "EnglandWales Scrubbed.json" and "Scotland Scrubbed.json"), we need some custom logic to facilitate this lookup. 

"ComplexTypes" was used to create this guide. No extra logic is needed here because the JSON file is called "ComplexTypes.json". 

### Adding the new type to the in memory collection in `et/configs.ts` (ET Only)

The tool needs to know how to add instances of this new type into configs, this includes conflict resolution/merging objects. In most simple cases `addToInMemoryConfig()` is the method to use. `upsertFields` is used to combine two arrays making use of the COMPOUND_KEYS (set up earlier) and taking a method to dictate where in the list to add the item (we use this to group similar objects together - but its purely aesthetic).

Alternatively, a seperate method can be created to handle this (see, `upsertNewCaseEvent()`) if more logic is needed (such as incrementing DisplayOrder of other CaseEvents). 

Whenever the tool needs to add objects into memory, these methods are to be called. It's recommended to use `addToInMemoryConfig()` where possible because this method is already called in the correct places. 

Remember to call `addToSession` as well to ensure that the newly added objects also exist in the current Session. `addToSession` does the same thing except adding to the Session file rather than in memory, these are just an array of objects to add back into memory at a later date (so the ET team doesn't care for ordering or manipulating other objects like explained above).

### Checking it all works

+ Create a blank session file (either copy and change an existing one or just run the tool and it'l generate a blank one)
+ Add an array for the new type (ie, "ComplexTypes") and add some object(s) into the array
+ Restore a previous session (and select the one manually edited)
+ Generate spreadsheets
+ Import into CCD
+ Profit

### Add a journey for the new type (optional)

At this point the tool already supports the new type, it will load in objects stored in Session, but for complete support its probably nice to create a journey so that the user doesnt need to manually modify the session file. 

See [Create a new journey](https://github.com/hmcts/flex-ui/wiki/Creating-a-new-Journey) for more details on this. It is advisable to add a method into `ccd.ts` for creating a new object using an `answers` object (check the other methods in this file for an example)