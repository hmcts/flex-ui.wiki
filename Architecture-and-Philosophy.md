# Introduction

This tool was created to aid in ExUI related work by the ET Team. It was created specific to ET and then refactored to allow for other teams to build upon it.

# Journeys

Each feature is called a journey, and is usually a CLI guided process to completeting some task (such as creating a new CaseField). Files found in the "journeys" folder and loaded at startup and will appear in the main menu. The anatomy of a journey is as follows:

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
  /** Name of the journey as used by FlexUI to determine overrides (ie, if an et journey has the same name as a base journey, discard the base journey) *?
  alias: string
}
```

This defines what appears in the main menu, where in the list it appears and the entrypoint/function to call when selected. All inbuilt functions are journeys, so there are many examples to use when creating new ones.

# Inquirer

The node module inquirer allows for creating interactive CLI experiences, it is used to guide the user through journeys. 

# Extensibility

All efforts have been made to keep the tool as open to extension as possible. Team specific logic has, for the most part, been contained is a subfolder for that team (ie, "et" for Employment Tribunals).

# How ET uses this tool

The tool reads in the raw JSON files (that go into forming the spreadsheet config), and makes modifications in-memory until the user is ready to export and load into CCD. A session file is created to keep track of changes/insertions so that fields/objects can be "re-played" any amount of times. 

Most logic is contained within the "et" subfolders as it is unclear how transferable our way of working is to other teams. While the tool does not have complete support for the ET workload yet, such functionality can be easily added in future as required. 

Last reviewed: 30/11/2022