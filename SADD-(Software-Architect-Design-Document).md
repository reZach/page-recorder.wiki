# Outline
This document is meant to outline the architecture for the Page Recorder ("PR"). This document is not meant to go into technical specifics but outline the project as a whole, what it does, and how it should function.

# Function
The function of the PR is to record user actions as they browse and navigate through websites. The user actions that PR records are button clicks, input, radio and select elements that are interacted with by the user. In addition to user actions, the PR also records the URLs that users visit as they navigate through a website and any additional data on a page that the user decides to capture.

The actions that are recorded by PR can be translated into automation-specific code (this would be Puppeteer code, or some other automation library). By using the PR, users can generate code they can run to automate specific tasks.

# End goal
The end goal of the PR is to create [connectors](https://github.com/reZach/my-budget/wiki/Creating-a-new-connector) for [My Budget](https://github.com/reZach/my-budget). Users will use PR while logging into their bank's website and PR will record the buttons and actions the user takes to navigate to their bank's website transaction page. Users will select the transaction data that is on the page. The PR will generate Puppeteer code that programmatically logs into a bank's website and retrieves transaction data.

This code that PR generates will be placed in My Budget's source code, and allow other users of the same bank to pull transaction details automatically.

# Components
PR will consist of three components; an extension menu, a recorder and a generator, we will go over the details of all three below.

## The extension menu
After installing the PR extension, and clicking on it's icon in the browser, a menu will display as a [popup](https://developer.chrome.com/extensions/user_interface#popup). The popup will have a few interactible elements; buttons that start and stop the PR recording (explained below), a "select" button and "select many" button. The "select" and "select many" buttons will only be enabled if PR is actively recording user actions.

Once clicked, the "select" button will highlight the background color of the HTML element the user's mouse is hovering over, similar to how the element is highlighted when using the HTML inspector in a browser. [Here](https://stackoverflow.com/a/45985603/1837080) might be a good place to start when looking for implementation details. Clicking an element will save that element's CSS selector and pull the element's innerHtml value, or otherwise string representation of the value, into a list of values captured by the PR. This list of values will be shown in the extension's menu popup, along with the current page (URL) that the value came from. At any time, a user may click a "X" in the popup, which will reside next to the value captured, if the user wishes to discard capturing this value.

The "select many" button will work in a similar way that the "select" button works. After clicking the "select many" button, the user may click any number of elements on the page (each click saving that element's CSS selector). If capturing transaction data for a My Budget connector, the user would select the relevant pieces of transaction data that are visible on the page (date, category, amount, etc). Once all relevant pieces of data are selected, and the values of this data is correct, the user can select the "select area" button, that was made visible in the extension's popup after clicking on the "select many" button and at least one individual element was selected.

Clicking the "select area" button will continue to highlight the HTML node the user is hovering over. The user at this stage of the process should select the area of the page that contains all of the pieces of data the user selected previously. If transaction data was selected on a given page and this transaction detail was in a `<ul>`, the user would select the area of the page where their cursor highlighted all transaction data. Clicking on the page and selecting the area would store a CSS selector on the element that was clicked. 

_* it will be the CSS selectors that have been clicked that will be used in the generated code (explained below) that will pull appropriate values from the DOM as the automation-library code is run._

## The recorder
The recorder is responsible for recording events the user takes while using PR. At a high level, these are the functions the recorder will do:

1. Upon being activated on a page (by means of activating the browser extension), the recorder will create a DOMContentLoaded event. In this event, the recorder will capture the current URL the user is visiting.
2. The recorder will create an additional listener for click events - capturing a css selector for each button, input or select element that was interacted with. Each event that occurs will be captured in an array.
3. The recorder will also create a window unload event. When the window is unloaded (when the user is navigating to a new page), the recorder will send all events to a background thread (specific to Chrome extensions, other browser's extensions may work differently) where the events are saved to a file. The file format of this data will be json.
4. Once the user is finished using PR, the recorder will stop performing any actions and save any pending actions to file.

_* if step 3 does not work, another option is to save actions to localstorage instead of a file. Saving to localstorage will likely be done in the extension's main script, and not any background thread._

## The generator
The generator is responsible for reading the file generated by the recorder and generating code specific to the automation language the user decides. The generator, in theory, could create _any_ type of code in any language, but to start, only Puppeteer will be generated from data from the recorder.

For generating Puppeteer code, the generator will use file system commands or library to load the data file the recorder made, and write out to a .js file the specific commands Puppeteer expects. A sample command that the generator might create is `page.navigate("https://www.myurl.com/newpage");`. The generator will use elements selected with the "select", "select many", "select area", and input elements that were defined in the "Function" header to generate code that selects these elements programmatically, and stores values (as-appropriate). 

At the end of the generated code, a JSON object will be returned with any data that was selected during the process of using PR. It is within this JSON object that will contain transaction data to be used by My Budget.