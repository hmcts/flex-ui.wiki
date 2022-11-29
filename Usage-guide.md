# Introduction 

This will be a walkthrough of creating a very basic event using the tool. We won't be able to demonstrate using callbacks as that requires modifying a seperate project (`et-ccd-callbacks`) though this is fully supported. 

Guide was authored on 11th August, questions may be in a different order or worded slightly different. But the general gist should remain the same.

The general philosophy this program takes is that everything revolves around CaseField. Virtually every feature is available under the "Upsert a single field" journey and as a standalone journey. 

This guide will take us through creating a new event "HMCTS helpers" and creating a couple of pages of different field types.

## Requirements

Make sure node v14+ is installed and install dependencies with `npm install`

Copy `.example.env` and name as `.env` changing the environment variables inside to match your system. The example file shows my configuration where every repo sits in a folder called hmcts.

Start the program with `npm run start`

## Name the session

This is optional, by default each session gets the name of `session_TIMESTAMP`. This isn't very descriptive of what we're doing. So pick a sensible name. 

Select `Rename current session (session_1660230423)` and give it a good name

## Create an Event 

Select `Create Event` and walkthrough the questions. By the end of the flow the terminal should look similar to:

```
? What do you want to do? Restore a previous session
? Select a previous session 01-Example-Guide.session.json
? What do you want to do? Create Event
? What's the ID of the new Event? helpersTest
? Select the CaseTypeID ET_EnglandWales
? Give the new event a name (shows in the event dropdown) HMCTS helpers
? Give the new event a description An example of the ExUI helper tool
? Where should this event appear in the caseEvent dropdown (DisplayOrder)? 10
? What state should the case be in to see this page? (PreConditionState(s)) *
? What state should the case be set to after completing this journey? (PostConditionState) *
? Enter an EventEnablingCondition (optional) 
? Provide a value for ShowEventNotes N
? Should there be a Check Your Answers page at the end of this event? Y
? Do we need a callback before we start? (optional) 
? Do we need a callback before we submit? (optional) 
? Do we need a callback after we submit? (optional) 
```

I've left callbacks blank here but you can add a URL here. Starting the URL with a slash ('/') will automatically prepend the `${ET_COS_URL}`.

## Create a single field (Label)

Select `Create a single field` from the main menu

```
? What do you want to do? Create a single field
? Select the CaseTypeID ET_EnglandWales
? What event does this new field belong to? helpersTest
? What's the ID for this field? testFieldLabel
? What text (Label) should this field have? We are interested in collecting some information about your development setup
? Enter a field show condition string (optional) 
? What page will this field appear on? 1
? Whats the PageFieldDisplayOrder for this field? 1
? What's the type of this field? Label
? Does this page have a custom title? (optional) What OS do you use?
? Enter a page show condition string (optional) 
? Enter the callback url to hit before loading the next page (optional) 
? Do we need this field duplicated under another caseTypeId? ET_Scotland
```

Notice here that some fields have autocomplete enabled. For example when giving the FieldType, typing "La" is enough to get "Label" to show up. Some questions save your previous answers or suggest relevent defaults in the case of field ordering.

We also get asked if we want to provide a page title and a page show condition, this only shows for the first field on a page as its redundant information on other fields on the same page.

The final question here is about duplicating fields, usually we want to deuplicate the fields in the other region (so we can develop EnglandWales and Scotland in parallel). If this is relvent, select the CaseTypeID to duplicate to and all relevant objects relating to the field will be duplicated. Or select "Don't duplicate"

## Create a single field (FixedRadioList)

We are creating a new FixedRadioList field that will use values that don't currently exist in the config. A seperate journey exists for creating Scrubbed items, but it can also be done in this journey by selecting <custom> when asked for the FieldTypeParameter. The FieldTypeParameter question will only be asked when creating a field that needs one. If you don't get asked and were expecting to be, please submit an issue!

```
? What do you want to do? Create a single field
? Select the CaseTypeID ET_EnglandWales
? What event does this new field belong to? helpersTest
? What's the ID for this field? testFieldFixedRadioList
? What text (Label) should this field have? What environment are you developing on?
? Enter a field show condition string (optional) 
? What page will this field appear on? 1
? Whats the PageFieldDisplayOrder for this field? 2
? What's the type of this field? FixedRadioList
? What's the parameter for this FixedRadioList field? <custom>
? What's the name of the new Scrubbed list? frl_environments
? What should be displayed to the user when selecting this option? Windows
? Give a ListElementCode for this item Windows
? Whats the DisplayOrder for this item? 1
? Add another? Yes
? What should be displayed to the user when selecting this option? Mac
? Give a ListElementCode for this item Mac
? Whats the DisplayOrder for this item? 2
? Add another? Yes
? What should be displayed to the user when selecting this option? Linux
? Give a ListElementCode for this item Linux
? Whats the DisplayOrder for this item? 3
? Add another? No
? What HintText should this field have? (optional) Select the OS you're using
? Is this field READONLY, OPTIONAL, MANDATORY or COMPLEX? MANDATORY
? Should this field appear on the CYA page? Y
? Do we need this field duplicated under another caseTypeId? ET_Scotland

```

## Create a single field (conditional TextArea)

It's common to ask for more details when the user selects a certain option. We'll create a TextArea that appears when the user selects Windows in the previous field

```
? What do you want to do? Create a single field
? Select the CaseTypeID ET_EnglandWales
? What event does this new field belong to? helpersTest
? What's the ID for this field? testWindowsTextArea
? What text (Label) should this field have? How are you finding WSL?
? Enter a field show condition string (optional) testFieldFixedRadioList="Windows"
? What page will this field appear on? 1
? Whats the PageFieldDisplayOrder for this field? 3
? What's the type of this field? TextArea
? What HintText should this field have? (optional) Use this box to vent your greivances
? Is this field READONLY, OPTIONAL, MANDATORY or COMPLEX? OPTIONAL
? Should this field appear on the CYA page? Y
? Enter a min for this field (optional) 
? Enter a max for this field (optional) 
? Do we need this field duplicated under another caseTypeId? ET_Scotland
```

The field show condition qestion is new here, enter a condition in the same format as you would in JSON but don't worry about escaping quotes

## Create a single field (second page with a page show condition)

Finally, we want to create a second page that only shows if the user selected "Mac"

```
? What do you want to do? Create a single field
? Select the CaseTypeID ET_EnglandWales
? What event does this new field belong to? helpersTest
? What's the ID for this field? testSecondPageLabel
? What text (Label) should this field have? You selected ${testFieldFixedRadioList} on the previous page
? Enter a field show condition string (optional) 
? What page will this field appear on? 2
? Whats the PageFieldDisplayOrder for this field? 1
? What's the type of this field? Label
? Does this page have a custom title? (optional) 
? Enter a page show condition string (optional) testFieldFixedRadioList="Mac"
? Enter the callback url to hit before loading the next page (optional) 
? Do we need this field duplicated under another caseTypeId? ET_Scotland
```

## Save and Export

The session file gets saved to after each journey iteration. So its also handy for quitting and restarting if a mistake is made mid flow (inquirer doesn't seem to support going back natively - we could implement our own solution but journeys are fairly short anyway). 

You're free to exit and come back at any time, using `Restore a previous session` to load data back.

Aside from the session file, nothing has been modified yet. 
We can do that by selecting `Save to JSONs and Generate spreadsheets` and then `Import configs into CCD`.

## Admiring your work

You should now see your work on localhost, check it out

<img width="926" alt="image" src="https://user-images.githubusercontent.com/43950645/184178217-96404939-350c-40f1-985b-a791f4f992db.png">

<img width="766" alt="image" src="https://user-images.githubusercontent.com/43950645/184178281-66ee025f-d186-4756-90a2-222d80b125c7.png">

<img width="607" alt="image" src="https://user-images.githubusercontent.com/43950645/184178331-833754c5-2d60-4c1e-ae82-e48177e6e460.png">

<img width="1792" alt="image" src="https://user-images.githubusercontent.com/43950645/184178501-643c9365-05da-4b3d-ad14-abf6cb71ccf0.png">

## Starting over

You'll see the modifications made in the definitions repo. You can safely reset the branch knowing that the session is saved and can be re-applied whenever.

## Going further

All of these journeys can be accessed as standalones and don't need to be done as part of a massive flow like this. There's also a callback populated field journey and EventToComplexType journey that are not covered here. 

### Callback Populated Field

This is just a "macro" for creating two fields whereby one of them is a hidden Text field (this should be populated in your callback) and a visible field that references the hidden field one to show its' content.

It creates data similar to:

```js
    "CaseField": [
      {
        "CaseTypeID": "ET_EnglandWales",
        "ID": "testCallbackPopulated",
        "Label": "Placeholder",
        "FieldType": "Text",
        "SecurityClassification": "Public"
      },
      {
        "CaseTypeID": "ET_EnglandWales",
        "ID": "testCallbackPopulatedLabel",
        "Label": "${testCallbackPopulated}",
        "FieldType": "Label",
        "SecurityClassification": "Public"
      }
    ],
    "CaseEventToFields": [
      {
        "CaseTypeID": "ET_EnglandWales",
        "CaseEventID": "helpersTest",
        "CaseFieldID": "testCallbackPopulated",
        "DisplayContext": "READONLY",
        "PageID": 2,
        "PageDisplayOrder": 2,
        "PageFieldDisplayOrder": 1,
        "RetainHiddenValue": "No",
        "PageLabel": "Second page"
      },
      {
        "CaseTypeID": "ET_EnglandWales",
        "CaseEventID": "helpersTest",
        "CaseFieldID": "testCallbackPopulatedLabel",
        "DisplayContext": "READONLY",
        "PageID": 2,
        "PageDisplayOrder": 2,
        "PageFieldDisplayOrder": 2
      }
]
```