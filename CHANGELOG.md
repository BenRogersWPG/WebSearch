# Changelog
## \[7.0.8] (2026-12-06)
### Features
* If the integrated browser is enabled, the extension will not display a notification anymore. This is because the notification would pause the integrated browser until the notification is dismissed. This was a poor user experience, so the notification has been removed. It used to say" *Paused due to Notification. Dismiss the notification to continue using the browser.*

### Documentation
* Updated image links in the Readme to be direct links instead of relative. Relative links were causing issues when the extension was being displayed in the VS Code for the Web extensions marketplace detail.

### House Keeping
* Tested on VS Code 1.149 🧪
* Updated a few dependencies

## \[7.0.7] (2026-11-27)
### House Keeping
* Tested on VS Code 1.148 🧪
* Updated a few dependencies

## \[7.0.6] (2026-10-09)
### House Keeping
* Tested on VS Code 1.141 🧪
* Updated a few dependencies

## \[7.0.5] (2026-09-24)
### House Keeping
* Tested on VS Code 1.139 🧪
* Updated a few dependencies

## \[7.0.4] (2026-09-05)
### House Keeping
* Tested on VS Code 1.136 🧪
* Updated a few dependencies

## \[7.0.3] (2026-08-13)
### House Keeping
* Tested on VS Code 1.133 🧪
* Updated a few dependencies

## \[7.0.2] (2026-07-26)
### House Keeping
* Tested on VS Code 1.130 🧪
* Updated a few dependencies

## \[7.0.1] (2026-06-25)
### House Keeping
* Tested on VS Code 1.126 🧪
* Updated a few dependencies

## \[7.0.0] (2026-06-21)
### Features
* New setting, `setting(webSearch.openInIntegratedBrowser)` (default: true) will allow you to open search results in the integrated browser instead of the default system browser. This can be useful for users who prefer to keep their browsing within VS Code or want a more seamless experience. If you wish to open search results in your default system browser, simply set `webSearch.openInIntegratedBrowser` to false.

### House Keeping
* Tested on VS Code 1.125 🧪
* Updated a few dependencies

## \[6.14.8] (2026-06-16)
### House Keeping
* Tested on VS Code 1.124 🧪
* Updated a few dependencies

## \[6.14.7] (2026-05-30)
### Features
* Updated the minimum required version of Visual Studio Code to 1.120.0. Users on older versions (below 1.120.0) will need to update VS Code to continue using this extension. This change was made to leverage new features and improvements introduced in recent versions.

### House Keeping
* Tested on VS Code 1.122 🧪
* Updated a few dependencies

## \[6.14.6] (2026-05-11)
### Features
* Replaced the npm package `get-google-suggestions` with a [GitHub repository version](https://github.com/BenRogersWPG/google-suggestions-benrogerswpg) of the package. The GitHub repository version is up to date and will allow for better maintenance of the package in the future.

### House Keeping
* Tested on VS Code 1.119 🧪
* Updated a few dependencies

## \[6.14.5] (2026-05-11)
### Features
* Replaced the npm package `get-google-suggestions` with a [GitHub repository version](https://github.com/BenRogersWPG/google-suggestions) of the package. The GitHub repository version is up to date and will allow for better maintenance of the package in the future.

### House Keeping
* Tested on VS Code 1.119 🧪
* Updated a few dependencies

## \[6.14.4] (2026-05-10)
### Features
* Updated the minimum required version of Visual Studio Code to 1.118.0. Users on older versions (below 1.118.0) will need to update VS Code to continue using this extension. This change was made to leverage new features and improvements introduced in recent versions.

### House Keeping
* Tested on VS Code 1.119 🧪
* Updated a few dependencies

### Code Cleanup
* Removed mentions of Stack Overflow in Readme, as it is no longer a default search engine
* Updated unit tests to match new search engine list
* Updated the snippet to match the new search engine list

## \[6.14.3] (2026-04-25)
### Features
* Updated the minimum required version of Visual Studio Code to 1.116.0. Users on older versions (below 1.116.0) will need to update VS Code to continue using this extension. This change was made to leverage new features and improvements introduced in recent versions.

### House Keeping
* Tested on VS Code 1.117 🧪
* Updated a few dependencies

### Documentation
* Added some of the new badges to the project readme

## \[6.14.2] (2026-04-20)
### House Keeping
* Tested on VS Code 1.116 🧪
* Updated a few dependencies

### Documentation
* Updated extension badges as the badge provider no longer supports Microsoft Visual Studio Marketplace badges.

## \[6.14.1] (2026-04-14)
### House Keeping
* Tested on VS Code 1.115 🧪
* Updated a few dependencies

## \[6.14.0] (2026-04-04)
### Features
* Replaced the npm package `get-google-suggestions` with a [GitHub repository version](https://github.com/BenRogersWPG/get-google-suggestions) of the package. This is because the developer is no longer maintaining the npm package. The GitHub repository version is up to date and will allow for better maintenance of the package in the future.

### House Keeping
* Tested on VS Code 1.114 🧪
* Updated a few dependencies

## \[6.13.0] (2026-03-28)
### Features
* Updated the minimum required version of Visual Studio Code to 1.110.0. Users on older versions (below 1.110.0) will need to update VS Code to continue using this extension. This change was made to leverage new features and improvements introduced in recent versions.

### House Keeping
* Tested on VS Code 1.113 🧪
* Updated a few dependencies

## \[6.12.9] (2026-03-22)
### House Keeping
* Tested on VS Code 1.112 🧪
* Updated a few dependencies

### Features
* Added in Claude Code (Anthropic) new chat as a possible search engine

## \[6.12.8] (2026-03-09)
### House Keeping
* Tested on VS Code 1.111 🧪
* Updated a few dependencies

## \[6.12.7] (2026-03-04)
### House Keeping
* Tested on VS Code 1.110 🧪
* Updated a few dependencies

## \[6.12.6] (2026-02-08)
### House Keeping
* Tested on VS Code 1.109 🧪
* Updated a few dependencies

### Features
* Added in GitHub Code Search as a default search engine

### Code Cleanup
* Removed Stack Overflow as a default search engine
* Reordered the default search engine list, moving DuckDuckGo to the top, and Google to the bottom

## \[6.12.5] (2026-01-08)
### House Keeping
* Tested on VS Code 1.108 🧪
* Updated a few dependencies

## \[6.12.4] (2025-12-13)
### House Keeping
* Tested on VS Code 1.107 🧪
* Updated a few dependencies

## \[6.12.3] (2025-11-13)
### House Keeping
* Tested on VS Code 1.106 🧪
* Updated a few dependencies

## \[6.12.2] (2025-10-11)
### House Keeping
* Tested on VS Code 1.105 🧪
* Updated a few dependencies

## \[6.12.1] (2025-09-11)
### House Keeping
* Tested on VS Code 1.104 🧪
* Updated a few dependencies

## \[6.12.0] (2025-08-07)
### Features
* Updated the minimum required version of Visual Studio Code to 1.100.2. Users on older versions (below 1.100.2) will need to update VS Code to continue using this extension. This change was made to leverage new features and improvements introduced in recent versions.

### House Keeping
* Tested on VS Code 1.103 🧪
* Updated a few dependencies

## \[6.11.5] (2025-07-02)
### House Keeping
* Tested on VS Code 1.102 🧪
* Updated a few dependencies

## \[6.11.4] (2025-06-15)
### House Keeping
* Tested on VS Code 1.101 🧪
* Updated a few dependencies

## \[6.11.3] (2025-05-09)
### House Keeping
* Tested on VS Code 1.100 🧪
* Updated a few dependencies

## \[6.11.2] (2025-04-03)
### House Keeping
* Tested on VS Code 1.99 🧪
* Updated a few dependencies

## \[6.11.1] (2025-03-16)
### House Keeping
* Tested on VS Code 1.98 🧪
* Updated a few dependencies

## \[6.11.0] (2025-02-08)
### Features
* Updated the minimum required version of Visual Studio Code to 1.89.1. Users on older versions (below 1.89.1) will need to update VS Code to continue using this extension. This change was made to leverage new features and improvements introduced in recent versions.

### House Keeping
* Tested on VS Code 1.97 🧪
* Updated a few dependencies

## \[6.10.1] (2024-12-12)
### House Keeping
* Tested on VS Code 1.96 🧪
* Updated a few dependencies

## \[6.10.0] (2024-11-03)
### Features
* Updated the minimum required version of Visual Studio Code to 1.74.3. Users on older versions (below 1.74.3) will need to update VS Code to continue using this extension. This change was made to leverage new features and improvements introduced in recent versions.

### House Keeping
* Tested on VS Code 1.95 🧪
* Updated a few dependencies

## \[6.9.10] (2024-08-03)
### House Keeping
* Tested on VS Code 1.92 🧪
* Updated a few dependencies

## \[6.9.9] (2024-07-04)
### House Keeping
* Tested on VS Code 1.91 🧪
* Updated a few dependencies

## \[6.9.8] (2024-06-12)
### House Keeping
* Tested on VS Code 1.90 🧪
* Updated a few dependencies

## \[6.9.7] (2024-05-04)
### House Keeping
* Tested on VS Code 1.89 🧪
* Updated a few dependencies

## \[6.9.6] (2024-04-12)
### House Keeping
* Tested on VS Code 1.88 🧪
* Updated a few dependencies

## \[6.9.5] (2024-02-29)
### House Keeping
* Tested on VS Code 1.87 🧪
* Updated a few dependencies

## \[6.9.4] (2024-02-06)
### House Keeping
* Tested on VS Code 1.86 🧪
* Updated a few dependencies

## \[6.9.3] (2023-12-09)
### House Keeping
* Tested on VS Code 1.85 🧪
* Updated a few dependencies

## \[6.9.2] (2023-11-02)
### House Keeping
* Tested on VS Code 1.84 🧪
* Updated a few dependencies

## \[6.9.1] (2023-10-09)
### House Keeping
* Tested on VS Code 1.83 🧪
* Updated a few dependencies

## \[6.9.0] (2023-09-10)
### Features
* Added icons to the web search selection screen quickpick menu for better user experience (Issue #444)

### Code Cleanup
* Added more ideas for future development to the Readme 💡
* Added a few to-dos to the source code for future development

## \[6.8.1] (2023-09-09)
### House Keeping
* Tested on VS Code 1.82 🧪
* Updated a few dependencies

## \[6.8.0] (2023-08-23)
### Features
* Updated how search query URLs are built
* Now, any occurrence of the search term placeholder, `%s` will be replaced with the search term instead of only the first (Issue #428)

### House Keeping
* Updated a few dependencies

## \[6.7.9] (2023-08-05)
### House Keeping
* Tested on VS Code 1.81 🧪
* Updated a few dependencies

## \[6.7.8] (2023-07-22)
### Documentation
* Updated href on rating extension badge to go to the ratings tab on the  Microsoft Visual Studio Marketplace (Issue #396)

### House Keeping
* Updated a few dependencies

## \[6.7.7] (2023-07-09)
### House Keeping
* Tested on VS Code 1.80 🧪
* Updated a few dependencies

## \[6.7.6] (2023-06-11)
### House Keeping
* Tested on VS Code 1.79 🧪
* Updated a few dependencies

## \[6.7.5] (2023-05-28)
### House Keeping
* Updated a few dependencies

## \[6.7.4] (2023-05-04)
### House Keeping
* Tested on VS Code 1.78 🧪
* Updated a few dependencies

## \[6.7.3] (2023-04-16)
### House Keeping
* Updated a few dependencies

## \[6.7.2] (2023-04-02)
### House Keeping
* Tested on VS Code 1.77 🧪

### Code Cleanup
* Some minor code cleanup required from recent eslint rules
* Testing webpack

### House Keeping
* Updated a few dependencies

## \[6.7.1] (2023-03-19)
### Features
* Improved walkthrough steps that deal with the search bar to prompt user if the search bar setting is disabled

### Code Cleanup
* Added some comments to some newer sections of the code
* Cleaned and formatted code comments

## \[6.7.0] (2023-03-18)
### Features
* Reorganized extension settings subcategories to make the groupings more logical

### House Keeping
* Updated a few dependencies

## \[6.6.2] (2023-03-16)
### Features
* Wrote more unit tests to validate the extension

### House Keeping
* Updated a few dependencies

## \[6.6.1] (2023-03-14)
### Features
* Wrote many unit tests to validate the extension 🧪

### House Keeping
* Completed review and audit of when clauses in package.json as upcoming changes were noted in VS Code v1.76

## \[6.6.0] (2023-03-11)
### Features
* Fixed unit test system. Can now start writing unit tests for the extension
* I hope to code more tests in the near future

### House Keeping
* Updated a few dependencies

## \[6.5.1] (2023-03-09)
### Features
* Took new functionality to allow users to keep the search bar open if focus is lost out of beta (*added in version `6.5.0`*)

### Code Cleanup
* Played around with quickpick tooltips, (as noted in VS Code v1.76).
* The tooltips are not yet ready (only proposed in API), but I have kept the code in the source for future availability.
* Ensured extension does not use * activation event.

### Documentation
* Built new animation for the search bar walkthrough to demonstrate the relatively new autocomplete/suggest feature
* Redesigned the demo animation for the extension on the main Readme document
* Rearranged major animations of the Readme

### House Keeping
* Updated a few more dependencies

## \[6.5.0] (2023-03-05)
### Features
* Added new setting to allow users to keep the search bar open if focus is lost.
* Since this is in beta, I have set the default value of this feature to *false*. To give it a try, set the new `webSearch.keepSearchBarOpen` setting to true
* This new functionality allows you to reference your code or click out of the search bar, so you can return to it later.
* If you come across any bugs or have any suggestions with this beta, feel free to report it [(as an issue)](https://github.com/BenRogersWPG/WebSearch/issues/new/choose)

### Code Cleanup
* Added more ideas for future development to the Readme 💡
* Added a few to-dos to the source code for future development

### Documentation
* Improved the wording of an extension's setting.

### House Keeping
* Updated a few more dependencies

## \[6.4.4] (2023-03-02)
### House Keeping
* Tested on VS Code 1.76 🧪
* Updated a few dependencies
* Updated oldest VS Code support to 1.67.2 and above

### Code Cleanup
* Performed minor routine code cleanup
* Continued refactoring source code

## \[6.4.3] (2023-02-28)
### Features
* Took new functionality to elaborate on partial searches from selected text out of beta (*added in version `6.4.0`*)
* Migrated Linux context menu to use additional secondary command introduced in version `6.2.0` to make it easier for users to see this extension's keyboard shortcut

### House Keeping
* Updated a few dependencies

### Documentation
* Added a third extension badge for Microsoft Visual Studio Marketplace

## \[6.4.2] (2023-02-26)
### Features
* Assist users with new feature added in version `6.4.0`.
* If the new setting (allow users to append to the end of selected text searches) is enabled, but the search bar is disabled, it will invite the user to enable the search bar.

### Code Cleanup
* Added more ideas for future development to the Readme
* Added a few to-dos to the source code for future development

### House Keeping
* Updated a few dependencies

## \[6.4.1] (2023-02-23)
### Bug Fixes
* Fixed the walkthrough demo for selected text, as it broke during the new functionality 🐛
* Will keep testing the new beta feature `webSearch.addToSelectedText`, just added earlier today in version `6.4.0`

### Code Cleanup
* Added a few to-dos to the source code for future development

## \[6.4.0] (2023-02-23)
### Features
* Added new setting to allow users to append to the end of selected text searches
* This new functionality allows you to elaborate on partial searches to narrow down better search results.
* Enabling the new setting also allows you to gain suggestions from your selected text through the relatively new autocorrect suggestion functionality.
* Since this is in beta, you can turn off the feature by setting the new `webSearch.addToSelectedText` setting to false
* If you come across any bugs or have any suggestions with this beta, feel free to report it [(as an issue)](https://github.com/BenRogersWPG/WebSearch/issues/new/choose)

### Bug Fixes
* Fixed some boolean values in the package.json that were defaulted to strings

### Documentation
* Added documentation for the new beta setting

### House Keeping
* Updated a few dependencies

## \[6.3.2] (2023-02-21)
### Features
* Migrated Linux keybinding to additional secondary command introduced in version `6.2.0` to make it easier for users to edit keyboard shortcuts
* Improved logic of walkthrough steps to better assist new users add custom search engines

### Bug Fixes
* Updated title of the search bar to not mention *autocomplete* if user is on VS Code for the Web, as autocomplete only works on the desktop

### Documentation
* Completed process of writing function docstring entries
* Improved the wording of some sections of the Readme
* Added instructions to the Readme for how to configure trusted domains if using this extension on VS Code for the Web

### Code Cleanup
* Performed minor routine code cleanup 🧹
* Continued refactoring source code

### House Keeping
* Updated a few dependencies

## \[6.3.1] (2023-02-20)
### Bug Fixes
* The removal of unnecessary command activation event declarations from package.json in version `6.2.1` broke the extension for older versions of VS Code. This version fixes the issue by adding them back.

### Code Cleanup
* Added a few to-dos to the source code for future development

### House Keeping
* Updated a few dependencies

## \[6.3.0] (2023-02-19)
### Features
* Enhanced message logic that assists user to add custom search engines
* Greatly improved the helpfulness of user notifications in the walkthroughs. Information messages are now based on settings and familiarity with extension to better help usability

### Code Cleanup
* Replaced new suggest animation on the Readme with a GIF as not all browsers support .avif
* Removed some depreciated code
* Performed some refactoring to the source code
* Improved verbiage on the error button when a search engine is entered incorrectly
* Added a few to-dos to the source code for future development
* Added more ideas for future development to the Readme

### Documentation
* Started process of writing function docstring entries

### House Keeping
* Started project to track work on future features. Feel free to follow along on [GitHub Projects](https://github.com/users/BenRogersWPG/projects/2/views/1)

## \[6.2.3] (2023-02-18)
### Features
* Improved site action readability. The action label for PageSpeed Insights is now **"Run PageSpeed Insights on {selectedText}"**. This differs from before which was **"Search PageSpeed Insights for {selectedText}"**. The new label is much more applicable to the verbiage on the site.
* I plan to do this to more sites, or better yet, have a list in settings for alternative verbs.

### Documentation
* Added some to-dos to the source code to refactor
* Tweaked a few of the setting and command descriptions
* Added more ideas for future development to the Readme

### House Keeping
* Updated a few dependencies

## \[6.2.2] (2023-02-16)
### Code Cleanup
* Created new animations for project
* Added GIF back to Readme as not all browsers support .avif

### House Keeping
* Updated a few dependencies
* Ensured the extension uses the new LogOutputChannel API

## \[6.2.1] (2023-02-14)
### Code Cleanup
* Removed unnecessary command activation event declarations from package.json, now that vsce handles them automatically

### Documentation
* Improved one of the extension's setting descriptions

### House Keeping
* Updated a few dependencies

## \[6.2.0] (2023-02-12)
### Features
* Added new secondary command **Web Search** as the other existing command (*Web Search selected text*) was intended for the context menu specifically.
* This is to improve discoverability of the extension, as not all uses of the extension require selected text (you can just use the search bar)

### House Keeping
* Updated a few dependencies

## \[6.1.1] (2023-02-09)
### Documentation
* Added extension badge for rating (⭐⭐⭐⭐⭐) as the extension received its first review on Microsoft Visual Studio Marketplace. 😊*Huge thanks!*😊

### House Keeping
* Updated a few dependencies

### Code Cleanup
* Rearranged some of the `devDependencies`

## \[6.1.0] (2023-02-02)
### Features
* Took autocomplete out of beta (*added in version `6.0.0`*)
* Added mention of the new search bar autocomplete to the extension's walkthrough

### House Keeping
* Tested on VS Code 1.75
* Updated a few dependencies

### Code Cleanup
* Elaborated on a few to-dos in the source code for future development

### Documentation
* Updated Changelog to properly escape title headings in the markdown for past "*in progress*" entries
* Added more ideas for future development to the Readme

## \[6.0.1] (2023-01-31)
### Bug Fixes
* Addition of the new autocomplete search suggestions broke the web version of the extension. This version attempts to fix the version.

### House Keeping
* Updated a few dependencies

## \[6.0.0] (2023-01-29)
### Features
* Added beta support for Google suggestions / autocomplete for the extension.
* Start typing your search query and it will suggest queries
* Since this is in beta, you can turn off the feature by setting the new `webSearch.allowSuggestions` setting to false
* If you come across any bugs or have any suggestions with this beta, feel free to report it [(as an issue)](https://github.com/BenRogersWPG/WebSearch/issues/new/choose)
* If `webSearch.allowSuggestions` setting is enabled, the search bar will guide you as you begin your search
* Organized all extension settings into subcategories for easier organization

### House Keeping
* Updated a few dependencies

### Code Cleanup
* Added a few to-dos to the source code for future development

### Documentation
* Added more ideas for future development to the Readme

## \[5.3.0] (2022-12-18)
### Features
* Improved error reporting backend on project. Errors will now be presented to the user from Visual Studio Code's new LogOutputChannel API which was just finalized in VS Code release 1.74.

### Documentation
* Replaced extension badges for the Microsoft Visual Studio Marketplace

### House Keeping
* Updated a few dependencies

## \[5.2.22] (2022-12-13)
### House Keeping
* Updated a few more dependencies

### Code Cleanup
* Ported to new vsce library

## \[5.2.21] (2022-12-08)
### House Keeping
* Tested on VS Code 1.74
* Updated a few more dependencies

### Documentation
* Added a todo task for ensuring the extension uses the new LogOutputChannel API

## \[5.2.20] (2022-12-01)
### House Keeping
* Updated a few dependencies

## \[5.2.19] (2022-11-17)
### Documentation
* Improved changelog heading formatting to be more consistent

### House Keeping
* Updated a few dependencies

## \[5.2.18] (2022-11-12)
### Documentation
* Improved security policy for the project

## \[5.2.17] (2022-11-08)
### Documentation
* Improved extension settings by properly formatting enum descriptions

### House Keeping
* Tested on VS Code 1.73
* Updated a few more dependencies

## \[5.2.16] (2022-10-16)
### Documentation
* Updated Changelog to properly escape title headings in the markdown
* Added more ideas for future development to the Readme

### House Keeping
* Updated a few more dependencies

## \[5.2.15] (2022-10-08)
### Documentation
* Added a dev reference to my other VS Code extension

### House Keeping
* Tested on VS Code 1.72
* Updated a few more dependencies

## \[5.2.14] (2022-09-27)
### House Keeping
* Updated a few more dependencies

### Bug Fixes
* Improved notification setting enum as it was displaying the default selection twice

## \[5.2.13] (2022-09-25)
### Documentation
* Improved notification setting enum with labels and descriptions so they are easier to understand

### Code Cleanup
* Started development of converting the old setting enum to the new one, but instead just enabled backwards compatibility of the setting for existing users. Will evaluate if necessary to convert the setting over time.
* Cleaned up project code settings

## \[5.2.12] (2022-09-24)
### House Keeping
* Updated a few more dependencies

## \[5.2.11] (2022-09-19)
### House Keeping
* Updated a few more dependencies

## \[5.2.10] (2022-09-15)
### Code Cleanup
* Removed leftover files from ESLint conversion

### Behind The Scenes
* Updated ESLint configuration to JSON from JavaScript so project is entirely TypeScript

## \[5.2.9] (2022-09-13)
### Code Cleanup
* Consolidated source file location in project

### Behind The Scenes
* Updated webpack to TypeScript

## \[5.2.8] (2022-09-13)
### House Keeping
* Updated a few more dependencies

### Code Cleanup
* Performed minor routine code cleanup

## \[5.2.7] (2022-09-11)
### Bug Fixes
* Improved demo mode on the walkthrough, as it was not properly toggling user settings

### Code Cleanup
* Performed minor routine code cleanup

## \[5.2.6] (2022-09-11)
### Features
* Improved the logic of the extension's walkthrough to contextually know if *demo mode* has been turned off. Depending on the value of demo mode, it will assist the user with different helpful comments

### Code Cleanup
* Updated project use of new ESLint
* Improved naming conventions and coding practices to abide by new ESLint rules
* Removed gif of the extension as the project now uses AVIF. *The animation may not work on older browsers*
* Completed testing of new project icon, so removed PNG in favor of new WEBP image format

### Documentation
* Rewrote the description of the walkthrough
* Improved the wording of some sections of the walkthrough
* Ordered some items in the walkthrough to flow more logically
* Added more ideas for future development to the Readme

## \[5.2.5] (2022-09-08)
### Bug Fixes
* Restored the first screenshot in the walkthrough. I removed it for testing and it was not appearing.

## \[5.2.4] (2022-09-08)
### House Keeping
* Updated a few more dependencies

### Documentation
* Completely rewrote the alt tags for the images included in the project. This is to assist accessibility and contextually describe the images better as many of them have been updated since initially included in the project
* Improved the wording of some sections of the Readme

### Code Cleanup
* Completed conversion of all project images to new WebP image formats
* Consolidated image file location in project

## \[5.2.3] (2022-09-06)
### Bug Fixes
* The search bar will no longer accept empty text immediately when running the extension. User input must be entered first.

### Documentation
* Updated details on how to access the extension's walkthrough
* Removed secondary setting from showing up when adding search engines from the walkthrough to make it less daunting for new users

### Code Cleanup
* Testing WebP image formats for the project images
* Testing AVIF image formats for the project animation
* Removed unnecessary user settings from project
* Clean up of files from ESLint conversion

## \[5.2.2] (2022-09-05)
### Code Cleanup
* Migrated from TSLint to ESLint
* Streamlined extension by reducing dependencies
* Removed GitHub-only images from being included in VS Code package

### Documentation
* Updated screenshot for notifications to make it easier to read on light themes

## \[5.2.1] (2022-09-04)
### Documentation
* Improved formatting of extension's code, Readme, and Changelog
* Re-ordered some items in the Readme
* Replaced image in the walkthrough for the search bar as it was recently redesigned

### Code Cleanup
* Added some comments to some newer sections of the code
* Code comment cleanup
* Compressed all images using a newer algorithm, reducing size of extension package further

## \[5.2.0] (2022-09-03)
### Features
* You can now suppress information messages and/or warning messages from appearing. Check out the new setting `webSearch.messageLevels` to limit the messages! *This was my first experience using Typescript Enums, so it was a good learning experience.*
* The search engine selection screen (quick pick menu) now displays a title with the search query, making the search experience more unified
* Improved search engine URL error checking validation
* Updated error message to be more helpful when a search engine is entered with the search query wildcard being "%S" instead of "%s"

### Documentation
* Wrote a step-by-step how-to for how to add custom search engines in the settings and also in the project Readme
* Added notification message suppression to the extension's walkthrough
* Re-ordered some items in the Readme
* Improved the formatting of some sections of the Readme

### Code Cleanup
* Refactored the code that truncates long search queries so it can be used in multiple locations

## \[5.1.4] (2022-09-03)
### Documentation
* Improved the wording on some of the extension's walkthrough guides
* Added more ideas for future development to the Readme

### Code Cleanup
* Compressed all images, reducing size of extension package
* Removed all unused images from the repository

## \[5.1.3] (2022-09-01)
### Code Cleanup
* Streamlined extension by reducing dependencies

### Documentation
* Added more ideas for future development to the Readme

## \[5.1.2] (2022-09-01)
### Code Cleanup
* Greatly reduced extension package size by compressing the GIF animation which shows how extension / settings works

### House Keeping
* Updated a few more dependencies

## \[5.1.1] (2022-08-30)
### Features
* Improved speed of picking up search terms. Now if you type a search into the search bar and quickly press <kbd>Enter</kbd>, it will run the search faster

### Documentation
* Replaced emoji used in the demo walkthrough for selected text. It was not displaying properly on all operating systems
* Added another entry I am waiting for the VS Code API to update

### Code Cleanup
* Completely cleaned node_modules from repo

## \[5.1.0] (2022-08-28)
### Bug Fixes
* Completed fix for VS Code for the Web to address browser opening of URLs

## \[5.0.0] (2022-08-28)
### Features
* Extension will open URLs properly in native browser and not pester users with a pop up for external websites anymore
* Completely rewrote the webpack and VS Code for the Web sections. This is to prepare for the upcoming suggest autocomplete / autofill API system I am testing *privately*

### Behind The Scenes
* Updated how webpack is included and used
* Continued working on the autocomplete code to show search term suggestions

### Code Cleanup
* Added gitignore to the project to compact the package size

## \[4.2.10] (2022-08-27)
### House Keeping
* Updated a few more dependencies

## \[4.2.9] (2022-08-20)
### House Keeping
* Updated a few more dependencies

## \[4.2.8] (2022-08-09)
### Features
* Completely rewrote the search bar system. This is to prepare for the upcoming suggest autocomplete / autofill API system I am testing *privately*
* Reformatted the code to work with the upcoming search bar system
* Included help text for the search bar to guide users through typing in the search bar

### Documentation
* Updated development roadmap
* Added more ideas for future development to the Readme

### House Keeping
* Updated a few more dependencies

## \[4.2.7] (2022-08-02)
### Features
* Improved logic of walkthrough coding. If you run the walkthrough's demo mode with only one search engine, it will not display a message to select a search engine (*as there is only one*)
* Updated last item of the walkthrough, *Command Palette*, to be simply an informational message and not a command

### Documentation
* Removed hard-coded keyboard shortcut in the manual search setting description as the keyboard shortcut is dynamic based on the OS

### House Keeping
* Updated a few more dependencies

## \[4.2.6] (2022-08-01)
### Behind The Scenes
* Continued working on the autocomplete code to show search term suggestions

### Documentation
* Removed deprecated setting description from main Readme
* Replaced emoji used in the demo walkthrough for selected text. Looked a little busy on smaller screens.

### House Keeping
* Removed some unused files from the repository
* Added dependabot checks on GitHub Actions as well (already checking npm)
* Updated a few more dependencies

## \[4.2.5] (2022-07-24)
### Bug Fixes
* Completed fix for Linux web users (Linux users using VS Code for Web) to use the specific Linux keyboard shortcut, as it works for desktop Linux, but the web version was still showing the normal extension keybinding instead of the special one reserved just for Linux, introduced in release `4.1.13`. *I am still testing this, but I believe this version will fix it.* Now works properly when using Android phones or tablets.

### House Keeping
* Added some information to the Readme about how to access the relatively new extension walkthrough (Getting Started)
* Re-ordered the extension's features on the main Readme page

## \[4.2.4] (2022-07-23)
### Documentation
* Updated Linux keybinding graphic to have proper transparency - now it will look great on any background
* Re-ordered some items in the Readme

### Bug Fixes
* **\[In Progress]** Worked on fix for Linux web users (Linux users using VS Code for Web) to use the specific Linux keyboard shortcut, as it works for desktop Linux, but the web version was still showing the normal extension keybinding instead of the special one reserved just for Linux, introduced in release `4.1.13`.

### House Keeping
* Updated a few more dependencies

## \[4.2.3] (2022-07-19)
### Features
* Enforced all search engines to be valid URLs (now must begin with **http** or **https**). This will make it easier for users to add new search engines that can be used right away

### Bug Fixes
* **\[In Progress]**  Worked on fix for Linux web users (Linux users using VS Code for Web) to use the specific Linux keyboard shortcut, as it works for desktop Linux, but the web version was still showing the normal extension keybinding instead of the special one reserved just for Linux, introduced in release `4.1.13`.

### Documentation
* Added in the extension's settings that website search engines must begin with http or https
* Elaborated on some documentation to make it easier for new users
* Improved formatting of some areas of the documentation

### House Keeping
* Updated a few more dependencies

## \[4.2.2] (2022-07-18)
### Code Cleanup
* Started working on the autocomplete code to show search term suggestions
* Fixed a bug where the extension would show two entries for the keyboard shortcut in the Getting Started walkthrough when viewed on Linux web

### House Keeping
* Updated a few more dependencies

## \[4.2.1] (2022-07-14)
### Code Cleanup
* Depreciated the old `searchEngine` setting. Please use `searchEngines` to add all search engines you want to use
* Skipped over 4.2.0

## \[4.1.14] (2022-07-12)
### Features
* Refined the way errors are displayed in the extension. Now, the errors are displayed in the console before an error message is displayed. Before, the error message was not displayed until the error message was clicked or dismissed. This change is to make it easier to see the error message and is much better for usability

### Documentation
* Improved the wording of the extension's documentation surrounding the addition of additional search engines. Remember to add your own using `webSearch.searchEngines` in the extension's settings.

### House Keeping
* Updated documentation around Stack Overflow web search. Sometimes it requires a CAPTCHA. Either log in or accept cookies to prevent this - *nothing to do with the extension*.
* Tested extension on VS Code's new Do Not Disturb feature. Works great! *Use this if you wish to suppress warnings and information messages as I get around to coding a proposed setting to suppress messages*.
* Updated a few more dependencies

## \[4.1.13] (2022-07-10)
### Features
* Updated keybindings for Linux. The keybinding <kbd>Alt</kbd>+<kbd>\`</kbd> was reserved for OS-specific functions on Linux. This version of the extension will now work on Linux as well with a special keybinding of <kbd>Alt</kbd>+<kbd>s</kbd> only for Linux users.
Mac, Windows, and web users will still have the old keybinding <kbd>Alt</kbd>+<kbd>\`</kbd>.

### House Keeping
* Updated a few more dependencies

## \[4.1.12] (2022-07-03)
### Features
* Wrote some regular expressions to enforce proper URL pattern rules when entering in search engines. This will greatly help guide users through entering new search engines and prevent issues.

## \[4.1.11] (2022-07-03)
### Features
* Improved search engine validation system. The extension already error-checks all user-entered search engines. However, this release features some new code that ensures that any search engines that fail validation will alert the user via a notification will pop up with a button that will go right to the settings to resolve the issue. This makes sure all new search engines have the proper ``%s`` wildcard needed to perform the search.

### Documentation
* Added social preview image to repository

### House Keeping
* Updated a few more dependencies

### Bug Fixes
* Updated code to log and append any potential errors to the same output channel. Before, it would log to new output channels, and wasn't as clean as I would like it.

## \[4.1.10] (2022-06-28)
### Features
* Extension will display informative message if only one custom search engine has been entered in the settings. This way users will see why searches are performed immediately, and invites them to add more search engines in the settings if desired.
* Extension is now backwards compatible all the way back to VS Code v1.55.2 (*will continue testing for more opportunities*)
* Renamed default out-of-the-box search engine (Google) in the code, as I initially had plans to remove it, but it now works great.

### Documentation
* Removed some redundant lines from the Readme

## \[4.1.9] (2022-06-26)
### Documentation
* Updated main graphic of WebSearch in project with better arrow appearance and transparency
* Added more ideas for future development to the Readme

## \[4.1.8] (2022-06-26)
### Code Cleanup
* Moved some non project-specific settings out of the project's settings.json
* Played around with Microsoft Playwright for coding tests, but it is needing more testing before implementing into this project

## \[4.1.7] (2022-06-22)
### Features
* Made it easier to add new search engines to your settings from the walkthrough
* Added markdown links between a few settings that mention other settings, making it easier to navigate between them

### Documentation
* Improved the formatting of some sections of the Readme
* Added more ideas for future development to the Readme

### House Keeping
* Updated a few more dependencies

## \[4.1.6] (2022-06-19)
### House Keeping
* Updated a few more dependencies

## \[4.1.5] (2022-06-18)
### Features
* Added a better way to demo the selected text and context menu in the extension's new walkthrough
* Improved the flow of the extension's new walkthrough and made it more clear for new users

### Code Cleanup
* Fixed walkthrough step **Turn Off Demo Mode** to work properly
* Added VSCE to dev package requirements, to ensure latest version of VSCE is used

## \[4.1.4] (2022-06-17)
### Features
* Added support for more versions of VS Code (testing older version support)

## \[4.1.3] (2022-06-14)
### Documentation
* Increased project logo size to look better on larger screens (519x519px)
* Rearranged and improved the flow of the walkthrough
* Updated some of the wording of the Readme
* Updated keyboard shortcut image (in walkthrough) to have proper transparency effects

## \[4.1.2] (2022-06-13)
### Documentation
* Added some info badges to the project page. Trying Visual Studio Marketplace download count first to see how it works.

### House Keeping
* Updated a few more dependencies

## \[4.1.1] (2022-06-13)
### House Keeping
* Added sponsorship opportunity to the project using Visual Studio Code's latest milestone update (May 2022).

## \[4.1.0] (2022-06-11)
### Features
* Wrote a walkthrough for the extension. When first installing the extension, you will be taken to the walkthrough and it will guide you through using it and adding your own custom search engines. This is a major update to the extension's usability and will be very helpful to new users.

## \[4.0.3] (2022-06-06)
### Features
* Improved the search bar prompt functionality. The search bar will now remain open until the <kbd>Enter</kbd> key or <kbd>Esc</kbd> key is pressed, allowing you to copy text from your code even after initiating the extension.

### Documentation
* Updated all key commands in the documentation to use proper keyboard markup tags, such as <kbd>Alt</kbd>+<kbd>`</kbd>
* Added additional description to one of the recent extension settings, `useDefaultSearchEnginesList`. When enabled, the extension runs like **Demo Mode** and when disabled it will run with your custom search engines in the `searchEngines` setting (item/value pair).

### House Keeping
* Updated a few more dependencies

## \[4.0.2] (2022-05-25)
### House Keeping
* Updated a few more dependencies

## \[4.0.1] (2022-05-22)
### Features
* Improved warning and error message system. Errors with search engine URLs are now logged to the console with helpful messages to guide the user to fix the issue

### Documentation
* Moved around and rewrote some of the documentation to make it easier to find what you're looking for

## \[4.0.0] (2022-05-21)
### Features
* Added logic to toggle the display of default search engines in the Quick Pick list
* Extension will automatically run the search if there is only one search engine in the settings
* Added a new setting for handling default search engines only
* Added JSON snippet for easy adding default search engines to your settings.json file (use `searchengine` as the key)
* Backwards compatibility with previous versions should work, check your settings.json file for the new JSON snippet

### Documentation
* Added more ideas for future development to the Readme

### House Keeping
* Updated a few more dependencies

## \[3.0.2] (2022-05-17)
### House Keeping
* Updated a few more dependencies

## \[3.0.1] (2022-05-16)
### House Keeping
* Updated extension description for both the marketplace and GitHub based on new functionality
* Wrote some updated descriptions of some of the extension's settings
* Updated a few more dependencies

## \[3.0.0] (2022-05-15)
### Features
* New setting to enable manual searching if no text is selected when running the extension
* Extension will now only open the search results in a browser if a search engine is selected from the submenu
* Warnings will now be shown if the search engine is not selected or if the search query is empty

## \[2.2.6] (2022-05-15)
### House Keeping
* Updated extension icon to fit better in the bounding box
* Updated contribution instructions to add more information on ways to help this project

### Documentation
* Added more ideas for future development to the Readme

## \[2.2.5] (2022-05-14)
### House Keeping
* Cleaned up repository folders, making way for future cleanup

### Code Cleanup
* Made the information message more user friendly when performing a search

### Documentation
* Added more ideas for future development to the Readme

## \[2.2.4] (2022-05-14)
### Features
* Added DuckDuckGo as a search engine in the extension settings

### Documentation
* Added more screenshots of extension usage and settings
* Added GIF animation to show how extension / settings works

### House Keeping
* Moved all images into `images` folder

## \[2.2.3] (2022-05-13)
### House Keeping
* Fixing a bug with desktop version of the extension, may extend into other versions.

## \[2.2.2] (2022-05-13)
### House Keeping
* Updated a few more references to the old command

## \[2.2.1] (2022-05-12)
### Code Cleanup
* Consolidated the web search commands into a single command palette entry (previously there was one just for context menu and one for command palette)

### Documentation
* Added emoji to the Readme to lighten things up and make the sections more readable 📖

## \[2.2.0] (2022-05-10)
### Features
* Selected text will display in the search engine Quick Pick list, truncated to the first 60 characters
* Extension will warn you if you ran the extension without first selecting text
* Added Google PageSpeed Insights URL lookup as a new option in the extension settings for SEO testing
* Extension will warn you if you enter a search engine without a `%s` placeholder

### Code Cleanup
* Performed some more code refactoring

## \[2.1.0] (2022-05-08)
### Features
* Added support for keyboard shortcut <kbd>Alt</kbd>+<kbd>`</kbd> to run the extension

### Documentation
* Streamlined content of Readme

## \[2.0.0] (2022-05-07)
### Features
* Released support for VSCode for the Web [(vscode.dev)](https://vscode.dev/)

## \[1.1.6] (2022-05-07)
### House Keeping
* Updated a few more dependencies, now compatible with the latest versions of VSCode

## \[1.1.5] (2022-05-04)
### Code Cleanup
* Performed some code refactoring

### Documentation
* Attempted to create a dynamic submenu for the right click menu, but the VSCode API is not yet capable of this
* Added many more ideas for future development to the Readme

## \[1.1.4] (2022-05-03)
### Features
* Added more default search engines to the extension settings:
  - Wikipedia, Github, and Reddit

### House Keeping
* Updated a few more dependencies

### Documentation
* Improved formatting of Readme and Changelog

## \[1.1.3] (2022-05-01)
### House Keeping
* Version bumped all dependencies

## \[1.1.2] (2022-05-01)
### Code Cleanup
* Commencing dependency updates

### Documentation
* Improved formatting of Readme and Changelog

## \[1.1.1] (2022-05-01)
### Code Cleanup
* Prevented the extension from displaying nothing when the user had no search engines set
* Made minor code formatting updates
* Prepared project for dependency updates

## \[1.1.0] (2022-04-30)
### Features
* Added user setting to enable multiple search engines to be added
* Added submenu to the Command Palette to allow the user to select the search engine to use
* Maintained backwards compatibility with the old `webSearch.searchEngine` setting

### Documentation
* Added many more ideas for future development to the Readme

## \[1.0.1] (2022-04-22)
### Features
* Added user setting to control if the right click menu is enabled

### Documentation
* Improved formatting of Readme and Changelog

## \[1.0.0] (2022-04-22)
### Features
* Added right click functionality (right click any selected code to search)
* Added more search engine examples to Readme
* Updated project description in Readme
* Added markdown to custom settings description, making it easier to add new search engines

### Code Cleanup
* Moved repeated code to a function

### Documentation
* Added tags to project for easier discoverability
* Described new added functionality to Readme
* Added more future development ideas and to-dos

## \[0.1.5] (2022-04-20)
### Documentation
* Added more future development ideas and to-dos
* Added more search engine examples to Readme
* Updated project description in Readme

### Code Cleanup
* Cleaned up code in output folder

## \[0.1.4] (2022-04-19)
### Features
* Added software license to project
* Code comment cleanup

## \[0.1.3] (2022-04-19)
### Features
* Minor project title updates
* Added another future development idea to the project Readme

## \[0.1.2] (2022-04-19)
### Features
* Formatting updates to Readme
* Added additional properties to extension's package.json
* Added more future development ideas to the project Readme

## \[0.1.1] (2022-04-19)
### Features
* Minor formatting updates to project Readme
* Added screenshot of extension in use to Readme

## \[0.1.0] (2022-04-19)
### Features
* Added changelog to project
* Added extension icon

### Bug Fixes
* Fixing issue where it would search for all text in document, not just selected text.

## \[0.0.1] (2022-04-19)
Initial release to VSCode marketplace