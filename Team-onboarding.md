Note: This is a WIP for documenting what other teams need to adopt flex

## Start up

FlexUI expects a Team env var to be set. This dictates where it will look for both journeys and team specific setup code. Journeys are read from 
`journeys/base` and `journeys/${TEAM}`. Init code is read from `${TEAM}/init.ts` (optional).

##### How ET uses this

We use "et" as our Team envvar, journeys are loaded from `journeys/base` and `journeys/et`, with our init code run from `et/init.ts`. Our init code checks for the presence of certain env vars we need and makes a call to read in JSON contents from our definition repos.

## Configs

A generic `/configs.ts` file exists that contains a `sheets` object of type `ConfigSheets`. `ConfigSheets` is an object that stores arrays of each CCD Type. Team specific logic will be needed to read in your JSON files into `sheets` and then write back out to your JSON files after you're done. The `/configs.ts` file also contains helper methods for populating autocomplete lists used in journeys to create/modify CCD objects.

##### How ET uses this

ET split EnglandWales and Scotland configs into two seperate repos. This unfortunately means we cannot use the generic `sheets` object as we need to keep objects like `ComplexTypes` separate per region (they don't have a `CaseTypeID` that we can easily filter against). We use a file in `/et/configs.ts` to extend the base `configs.ts` where we are storing two types of `ConfigSheets` (one for EnglandWales and one for Scotland). The rest of this file contains logic for reading and writing to/from our definition repos, with a ton of logic for ordering the objects in a more readable way. 

## Authorisations

FlexUI has support for authorisations, and this is automated in ET, but no automation exists in the base journeys.

##### How ET uses this

ET's journeys all contain logic at the end of their 'upsert type' journeys to automatically generate authorisations based on what is hard coded into our `/et/configs.ts` file. We have further support planned for this, but up until now most of our fields and events have all required the same authorisations.

## Session files

A session is just a file that tracks the currently created/modified CCD types. This allows for replay-ability in the future

##### How ET uses this

ET use session files to track changes in tickets. For example, given RET-2948, a session file tracks all changes made during the development of RET-2948. Should the master branche change, the branch can be discarded and session file replayed to avoid any conflicts.

## Journeys

A journey is just a flow/macro/script and can be used to do anything. Defined in the base folder are journeys around creating/modifying CCD types and session manipulation. Teams can add their own specific journeys by adding them to their `journeys/${TEAM}` folder.

##### How ET uses this

ET has created a ton of extra journeys around various features. We have:
+ Converting JSON to XLSX (just calling the script in the definitions repo)
+ Importing XLSX into local CCD (calling a script from our ecm-ccd-docker repo)
+ Spinning up and tearing down local environments
+ Extra things around CCD type manipulation (de-duplicate, ordering, duplicating, finding unreferenced fields....these may eventually work their way into base journeys)
+ Creating a dummy case on ExUI
