# TLDR

Sessions hold modifications made to configs through answering questions. It does not care about the structure of config files, it is only concerned with grouping certain object types together. The main purpose of a session is to allow for repeatability in applying changesets. 

# Applying sessions

Upserting is used whereby:

+ Fields that don't exist in the config are simply added
+ Fields that do exist but are different get updated with whats in the session
  - Each field type has a CompoundKey associated with it, this is, a set of keys that make a field unique.
  - For example, CaseField has "ID", "CaseTypeID". Since the same ID can exist in different CaseTypes
  - Any other key on CaseField can be changed and it'll be updated in the spreadsheet, but changing either "ID" or "CaseTypeID" will result in that field being added

This means it's fine to have the same CaseEvent in multiple session files, for example, during ET3 Processing work, a session file was created for each ticket and all fields in ET3 Processing required the same CaseEvent. The CaseEvent was present in every session, but would be ignored when applying subsequent sessions.

# Limitations

As discussed, fields can be updated through upserting, but changing any of the compound keys will result in a new object being added. There are certainly situations where this is undesirable behaviour. Session files have an "added" property where all fields to upsert are stored, an enhancement may be to add the abilty to delete fields as well. To change a key thats part of a field's compoundkey it would simply delete the field first, and then re-add it under the new name.

The `session.ts` file currently references ET configs a lot because it contains logic for applying. This needs to be refactored for other teams to make use of this if the ET style of configs does not meet their needs

Last reviewed: 30/11/2022