# Introduction 

This will be a walkthrough of creating a very basic event using the tool. We won't be able to demonstrate using callbacks as that requires modifying a separate project (`et-ccd-callbacks`) though this is fully supported. 

Guide was authored on 30/11/2022, questions may be in a different order or worded slightly different. But the gist should remain the same.

This guide will take us through creating a new event "HMCTS helpers" showcasing different field types.

## Requirements

Make sure node v14+ is installed and install dependencies with `npm install`

Copy `.example.env` and name as `.env` changing the environment variables inside to match your system. The example file shows my configuration where every repo sits in a folder called hmcts.

Start the program with `npm run start`

## Create an Event 

Everything we need will be inside the "Upsert a CCD Type..." option in the main menu

Select `Upsert an Event` and walkthrough the questions. By the end of the flow the terminal should look similar to:

```
? What do you want to do? Upsert a CCD Type...
? What task do you want to perform? Upsert an Event
? What's the ID of the new Event? hmctsExample
? What's the CaseTypeID? ET_EnglandWales
? Give the new event a name (shows in the event dropdown) HMCTS Example
? Give the new event a description Example of FlexUI
? Where should this event appear in the caseEvent dropdown (DisplayOrder)? 10
? What state should the case be in to see this page? (PreConditionState(s)) *
? What state should the case be set to after completing this journey? (PostConditionState) *
? Enter an EventEnablingCondition (optional) 
? Provide a value for ShowEventNotes N
? Should there be a Check Your Answers page at the end of this event? Y
? Do we need a callback before we start? (optional) 
? Do we need a callback before we submit? (optional) 
? Do we need a callback after we submit? (optional) 
? Do we need this field duplicated under another caseTypeID? ET_Scotland
? Do we need this field duplicated under another caseTypeID? Don't duplicate
```

Here we've created a new event called HMCTS Example in ET_EnglandWales and then duplicated to ET_Scotland at the end. The other questions here are just filling in values for a CaseEvent type.

I've left callbacks blank here but you can add a URL here. Starting the URL with a slash ('/') will automatically prepend `${ET_COS_URL}`.

## Give the current session a name (optional)

You'll be asked to optionally give a name for the current session file when it detects that changes have been made without naming the session. Here we'll say "Yes" and give it a sensible name

```
Current session (session_1669824292) is not empty but has not had a name set. Would you like to do that now? Yes
? What should we called this session? 01-FlexUI-Demo
```

## Create a single field (Label)

Select `Create a single field` from the main menu

```
? What task do you want to perform? Upsert a single Field
? What's the CaseTypeID? ET_EnglandWales
? What event does this new field belong to? hmctsExample
? What's the ID for this field? <custom>
? What's the ID for this field? testFieldLabel
? What text (Label) should this field have? We are interested in collecting some information about your development setup
? Enter a field show condition string (optional) 
? What page will this appear on? 1
? Whats the PageFieldDisplayOrder for this? 1
? What's the type of this field? Label
? Does this page have a custom title? (optional) What OS do you use?
? Enter a page show condition string (optional) 
? Enter the callback url to hit before loading the next page (optional) 
? Do we need this field duplicated under another caseTypeID? ET_Scotland
? Do we need this field duplicated under another caseTypeID? Don't duplicate
```

Notice here that some fields have autocomplete enabled. For example when giving the FieldType, typing "La" is enough to get "Label" to show up. Some questions save your previous answers or suggest relevant defaults in the case of field ordering.

We also get asked if we want to provide a page title and a page show condition, this only shows for the first field on a page as its redundant information on other fields on the same page.

The final question here is about duplicating fields, usually we want to duplicate the fields in the other region (so we can develop EnglandWales and Scotland in parallel). If this is relevant, select the CaseTypeID to duplicate to and your answers will be copied and applied again for the target CaseTypeID.

## Create a single field (FixedRadioList)

We are creating a new FixedRadioList field that will use values that don't currently exist in the config. A separate journey exists for creating Scrubbed items, but it can also be done in this journey by selecting `<custom>` when asked for the FieldTypeParameter. The FieldTypeParameter question will only be asked when creating a field that needs one. If you don't get asked and were expecting to be, please submit an issue!

```
? What do you want to do? Upsert a CCD Type...
? What task do you want to perform? Upsert a single Field
? What's the CaseTypeID? ET_EnglandWales
? What event does this new field belong to? hmctsExample
? What's the ID for this field? <custom>
? What's the ID for this field? testFieldFixedRadioList
? What text (Label) should this field have? What environment are you developing on?
? Enter a field show condition string (optional) 
? What page will this appear on? 1
? Whats the PageFieldDisplayOrder for this? 2
? What's the type of this field? FixedRadioList
? What's the parameter for this FixedRadioList field? <custom>
? What's the name of the new Scrubbed list? frl_osSelection
? Which region(s) should this entry be added to? ET_EnglandWales, ET_Scotland
? What should be displayed to the user when selecting this option? Windows
? Give a ListElementCode for this item Windows
? Whats the DisplayOrder for this item? 1
? Add another? Yes
? Which region(s) should this entry be added to? ET_EnglandWales, ET_Scotland
? What should be displayed to the user when selecting this option? Mac
? Give a ListElementCode for this item Mac
? Whats the DisplayOrder for this item? 2
? Add another? Yes
? Which region(s) should this entry be added to? ET_Scotland
? What should be displayed to the user when selecting this option? Linux (Only appear in Scotland)
? Give a ListElementCode for this item Linux (Only appear in Scotland)
? Whats the DisplayOrder for this item? 3
? Add another? No
? What HintText should this field have? (optional) Select the OS you're using
? Is this field READONLY, OPTIONAL, MANDATORY or COMPLEX? MANDATORY
? Should this field appear on the CYA page? Y
? Do we need this field duplicated under another caseTypeID? ET_Scotland
? Do we need this field duplicated under another caseTypeID? Don't duplicate

```

Note in the last option we selected to only create Linux for the Scotland region. EnglandWales cases will only have two options where Scotland will have all three.

## Create a single field (conditional TextArea)

It's common to ask for more details when the user selects a certain option. We'll create a TextArea that appears when the user selects Windows in the previous field

```
? What task do you want to perform? Upsert a single Field
? What's the CaseTypeID? ET_EnglandWales
? What event does this new field belong to? hmctsExample
? What's the ID for this field? <custom>
? What's the ID for this field? testWindowsTextArea
? What text (Label) should this field have? How are you finding WSL?
? Enter a field show condition string (optional) testFieldFixedRadioList="Windows"
? What page will this appear on? 1
? Whats the PageFieldDisplayOrder for this? 3
? What's the type of this field? TextArea
? What HintText should this field have? (optional) Use this box to vent your grievances
? Is this field READONLY, OPTIONAL, MANDATORY or COMPLEX? OPTIONAL
? Should this field appear on the CYA page? Y
? Enter a min for this field (optional) 
? Enter a max for this field (optional) 
? Should the field retain its value when hidden? Yes
? Do we need this field duplicated under another caseTypeID? ET_Scotland
? Do we need this field duplicated under another caseTypeID? Don't duplicate
```
The field show condition question is new here, enter a condition in the same format as you would in JSON but don't worry about escaping quotes

## Create a single field (second page with a page show condition)

Finally, we want to create a second page that only shows if the user selected "Mac"

```
? What task do you want to perform? Upsert a single Field
? What's the CaseTypeID? ET_EnglandWales
? What event does this new field belong to? hmctsExample
? What's the ID for this field? <custom>
? What's the ID for this field? testSecondPageLabel
? What text (Label) should this field have? You selected ${testFieldFixedRadioList} on the previous page
? Enter a field show condition string (optional) 
? What page will this appear on? 2
? Whats the PageFieldDisplayOrder for this? 1
? What's the type of this field? Label
? Does this page have a custom title? (optional) 
? Enter a page show condition string (optional) testFieldFixedRadioList="Mac"
? Enter the callback url to hit before loading the next page (optional) 
? Do we need this field duplicated under another caseTypeID? ET_Scotland
? Do we need this field duplicated under another caseTypeID? Don't duplicate
```

## Save and Export

The session file gets saved to after each journey iteration. So its also handy for quitting and restarting if a mistake is made mid flow (inquirer doesn't seem to support going back natively - we could implement our own solution but journeys are fairly short anyway). 

You're free to exit and come back at any time, using `Restore a previous session` to load data back.

Aside from the session file, nothing has been modified yet. 
We can do that by selecting `Config (JSON/XLSX) Manipulation`, leave all three tasks selected and ENTER.

You'll be asked where your callbacks run so that Flex knows which IP address to use when generating the XLSX file. We don't care about this for now and can just ENTER through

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