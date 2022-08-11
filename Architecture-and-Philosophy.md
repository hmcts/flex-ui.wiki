# Introduction

This tool was created to aid in ExUI related work by the ET Team. It was created specific to ET and then refactored to allow for other teams to build upon it.

# Journeys

Each feature is called a journey, and is usually a CLI guided process to completeting some task (such as creating a new CaseField). Files found in the "journeys" folder and loaded at startup and will appear in the main menu. The anatomy of a journey is as follows:

```ts
export type Journey = {
  /** Alias used for grouping related journeys together */
  group?: string
  /** The text to display as an option to the user. Use a function to generate context-dependant text*/
  text: string | object | (() => string)
  /** A function used to check if the select journey text matches this journey (optional) */
  matchText?: (text: string) => boolean
  /** The main function to call to kick off the journey */
  fn?: () => Promise<any>
}
}
```

This defines what appears in the main menu, where in the list it appears and the entrypoint/function to call when selected. All inbuilt functions are journeys, so there are many examples to use when creating new ones.

# Inquirer

The node module inquirer allows for creating interactive CLI experiences, it is used to guide the user through journeys. 

# Extensibility

All efforts have been made to keep the tool as open to extension as possible. Team specific logic has, for the most part, been contained is a subfolder for that team (ie, "et" for Employment Tribunals).

