- [Introduction](#introduction)
- [Redesigning the Frontend](#redesigning-the-frontend)
- [Data-layer Improvements](#data-layer-improvements)
- [New Features](#new-features)
- [Needs Research](#needs-research)

---

**THIS DOCUMENT IS A WORK-IN-PROGRESS AND HAS NOT YET BEEN FINALISED**

Introduction
------------
The ParkitectNexus Client was created to easily let users install blueprints and savegames. As we started to fiddle around with modifying the game, we quickly came up with a few mod loading and distribution tools which we ended up integrating in the ParkitectNexus Client. The initial idea of the tool was to make it work quick and easy, but as the number of users of ParkitectNexus kept growing, the client attracted more and more attention and now has about 2500 users.

Ever since we've settled most of the bugs in the client, it is now time to move forward and improve its simplicity. The client should be clear and easy to use for experienced and unexperienced users. Aside of that, we also want to add features which simplify uploading of new assets to the ParkitectNexus website.

Redesigning the Frontend
------------------------
The application front-ends will be redesigned for all platforms, to improve upon its simplicity. The new front-end designs should have: [#11]

- An slick an clear design
- A design which suits it's platform (a native look-and-feel)
- All features should be easily accessible
- Tile based overview of installed mods, blueprints and saves
- Option to upload blueprints or saves to PN
- A simple screen for changing options, and use development options
  - Switch for logging level
  - Set default launch options (e.g. development mods only?)
  - Upload log
  - Open/view log
- A log viewer for client errors
- A clear error view when a mod compilation failed

Data-layer Improvements
-----------------------
Since the data layer was hacked together over time (which has actually been done quite well) there a a few flaws which may need changing. The following changes should be considered:

- Move as much as possible common logic to the data layer
- Improve testability and write unit tests for most, if not all, classes and methods [#12]
- Check if the data structure has been implemented logically and improve if necessary
- Change parkitectnexus URI protocol to use asset identifiers instead of full name/type/id instructions

New Features
------------
Over time we have thought up a few new features:

- Uploading blueprints
- Subscriptions
  - Authentication
  - Write data-layer logic for the PN API
- Savegame and blueprint dependency checker
- Add a launch option to only load development mods [#3] [#9]

Needs Research
--------------
The following items need some research:

- Detect the current version of Parkitect. This can be used as a compile-time definition. All mods can also be recompiled when parkitect has been updated.

[#3]: https://github.com/ParkitectNexus/ParkitectNexusClient/issues/3
[#9]: https://github.com/ParkitectNexus/ParkitectNexusClient/issues/9
[#11]: https://github.com/ParkitectNexus/ParkitectNexusClient/issues/11
[#12]: https://github.com/ParkitectNexus/ParkitectNexusClient/issues/12