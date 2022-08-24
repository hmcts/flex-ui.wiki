## Creating type enums

Copy the type/interface contents into a seperate file

Use this Regex to turn it into the contents for an enum:

+ find: (.+): .+
+ replace: $1 = '$1',

Example:

```
  CaseTypeID: string
  Channel: string
  TabID: string
  TabLabel: string
  TabDisplayOrder: number
  CaseFieldID: string
  TabFieldDisplayOrder: number
  FieldShowCondition: string
  TabShowCondition: string
  DisplayContextParameter: string
```

turns into 

```
CaseTypeID = 'CaseTypeID',
Channel = 'Channel',
TabID = 'TabID',
TabLabel = 'TabLabel',
TabDisplayOrder = 'TabDisplayOrder',
CaseFieldID = 'CaseFieldID',
TabFieldDisplayOrder = 'TabFieldDisplayOrder',
FieldShowCondition = 'FieldShowCondition',
TabShowCondition = 'TabShowCondition',
DisplayContextParameter = 'DisplayContextParameter',
```