# Define a Journey

A journey is a flow that usually contains CLI based questions to perform some config manipulation task. TLDR: Arbitrary code that makes itself accessible from the main menu.

# Anatomy of a Journey

The type definition for a Journey is as follows:

```ts
export interface Journey {
  /** Flag to disable showing up in the main menu */
  disabled?: boolean
  /** Alias used for grouping related journeys together */
  group?: string
  /** The text to display as an option to the user. Use a function to generate context-dependant text */
  text: string | object | (() => string)
  /** A function used to check if the select journey text matches this journey (optional) */
  matchText?: (text: string) => boolean
  /** The main function to call to kick off the journey */
  fn?: () => Promise<unknown>
  /** Name of the journey as used by FlexUI to determine overrides (ie, if an et journey has the same name as a base journey, discard the base journey) */
  alias: string
}
```

An example of a low-code journey is readConfigs:

```ts
const STATIC_TEXT = 'Flush memory and read in configs'

function getText() {
  const dateLoaded = getReadTime()
  const timeAgo = `${formatMsSpanNearestUnit(Date.now() - getReadTime())} ago`
  return `${STATIC_TEXT} (${dateLoaded ? timeAgo : 'NOT LOADED'})`
}

function matchText(text: string) {
  return text.startsWith(STATIC_TEXT)
}

function readConfig() {
  readInCurrentConfig()
  // Reload the session to sync up in-memory config with session data
  restorePreviousSession(session.name + SESSION_EXT)
}

export default {
  group: 'et-configs',
  text: getText,
  matchText,
  fn: readConfig
} as Journey
```

key|definition|example
-|-|-
group|tells the program where to put this option in the main menu. All journeys with a group of "et-configs" will appear together, these are sorted alphabetically|et-configs
text|either a string or a function that returns a string. Using a function enables context-aware text to be displayed on the main menu as seen above with adding on a timestamp|Create an Event
matchText|a function called with the selected journey text to give manual control over to the developer. It's used here to partially match the journey text as the timeAgo variable changes so often|`<see matchText function above>`
fn|the main entrypoint / function that executes when this journey is selected from the main menu. It can be syncronous or async, but it will not be called with a parameter|`() => process.exit(0)`


# Best practices

### Try to keep journeys small

The bulk of the logic in a Journey should be concerned with asking questions and formatting answers. If a journey is complex and has a lot of bespoke code, consider creating a seperate file outside of the journeys folder and then reference that inside the journey. This helps keep the file size small and encourages code re-use.

A good example of this is `duplicateCaseField`, the journey is responsible for asking questions and exporting methods for allowing other journeys to ask this question, but the main bulk of logic is seperate inside `et/duplicateCaseField.ts`

### Define questions at the top of the file

Keep the main purpose of the journey at the top of the file. It could be a good idea to define question contents as constants at the top (as seen in the ET journeys) so that question wording can be easily changed/re-used. 

Any helper methods should either go in their own file outside of the journey or be further down the file

### Keep the module exports at the bottom

Keep code layout consistent across journey files

### Question functions should take an answers object

This allows for easier chaining and borrowing of answers. By default inquirer will not ask a question if its already got an answer stored in its record. 

Be careful of reusing keys, where this cannot be avoided, clone the answers object and pass that through to minimise side effects. An example of this can be found in `journeys/et/createEventToComplexType.ts` in `askCaseFieldId` where the answers object is cloned with only CaseTypeID and CaseEventID set. 
We want to pass on the CaseTypeID and CaseEventID answers so the user is not prompted to enter the same information when creating a field, but both EventToComplexType and CaseField use "ID", and we DO NOT want to re-use this answer. 

```ts
...
    // Clear ID because we do want to ask the user for an ID for the new case field
    // we DO NOT want to reuse the ID answered previously for this EventToComplexType
    answers[key] = await createSingleField({
      [CaseFieldKeys.CaseTypeID]: answers[CaseFieldKeys.CaseTypeID],
      [CaseEventToFieldKeys.CaseEventID]: answers[CaseEventToFieldKeys.CaseEventID]
    })
...
```

### Use matchText sparingly

Letting the program match by `text` is often times enough. The only time it may not be enough is when your context aware text changes between generating the main menu options and selecting a journey. For example, the one shown above is enough to trigger this because the text changes if the user takes more than a millisecond to decide on an option. 

matchText is there to ensure the developer always has a way to reference their journey regardless of what context aware text is used, but this function is called for every journey in the list until a matching one is found. Not a big performance hit, but unnecessary.

It's also relatively easy to break other journeys this way, just define a matchText as `() => true` and every selection will end up calling this one journey. 

### Use subfolders

Use subfolders to keep journeys organised per team. For example, Employment Tribunal related journeys are using `journeys/et`. This also helps to avoid file naming clashes 