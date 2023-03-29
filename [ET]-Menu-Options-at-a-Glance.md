### Create default case in CCD

An automated process to create a sample case with optional events in EnglandWales and/or Scotland
+ et1Vetting
+ preAcceptanceCase
+ et3Response
+ addAmendHearing

Can optionally spin up a callbacks instance if required

### Create new session

Create and a name a new session file to hold JSON modifications in. A default session is created at program start, this is intended for splitting up work into multiple replayable sessions.

### Restore a previous session

Load a previously saved session. Will enumerate sessions contained in the `session` folder. Sessions are auto saved after each upsert action

### Rename current session

Rename the current session, will change the filename written to

### Git(hub) commands

A collection of common git tasks to perform in the ccd config repos

+ Add file(s) for commiting
+ Commit
+ Delete local branch
+ Discard / Stash Changes (optionally with a message)
+ Fetch
+ Open a PR for active branches
+ Pull
+ Push (non/force)
+ Status
+ Switch Branch (new/existing)

Opening a PR requires GitHub's CLI to be installed and logged in (one time process). It'll ask questions about what changed and whether its a breaking change and then open PRs following ET's format

### Docker / ECM Setup

A collection of tasks for managing docker containers and bringing up your local environment

Command | Explanation
-|-
Kill and remove docker containers associated with ExUI | Runs `docker kill` on a list of containers known to be used by ET
Delete volumes associated with old containers | Runs `docker image rm` on volumes used by ET
Docker prune | Runs `docker system prune --volumes -f` to completely clear ET related docker stuff
Pull the latest images | Runs `./ccd compose pull` in `ecm-ccd-docker`
Create ccd network in docker | Runs `./ccd init` in `ecm-ccd-docker`
Run up/build containers | Runs `./ccd compose up -d` in `ecm-ccd-docker`
Add users and ccd roles | Runs `./bin/ecm/init-ecm.sh` in `ecm-ccd-docker`
Initialize database | Runs `./bin/init-db.sh` in `et-ccd-callbacks`
Choose what do with configs... | A submenu with the same options as Config Manipulation
Create a case... | A submenu with the same options as Create default case in CCD

### Upsert a CCD Type...

Submenu for creating or modifying CCD objects. [Check here](https://github.com/hmcts/flex-ui/wiki/CCD-Sheet-Support) for the current list of supported types

### Flush memory and read in configs

Rebuild the in-memory representation of the JSON config files from file

### Config (JSON/XLSX) Manipulation

Submenu for saving back to JSON files, generating the XLSX file from JSON and then loading in to CCD where aach stage is an optional task