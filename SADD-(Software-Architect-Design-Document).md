# Outline
This document is meant to outline the architecture for the Page Recorder ("PR"). This document is not meant to go into technical specifics but outline the project as a whole, what it does, and how it should function.

# Function
The function of the PR is to record user actions as they browse and navigate through websites. The user actions that PR records are button clicks, input, radio and select elements that are interacted with by the user. In addition to user actions, the PR also records the URLs that users visit as they navigate through a website and any additional data on a page that the user decides to capture.

The actions that are recorded by PR can be translated into automation-specific code (this would be Puppeteer code, or some other automation library). By using the PR, users can generate code they can run to automate specific tasks.

# End goal
The end goal of the PR is to create [connectors](https://github.com/reZach/my-budget/wiki/Creating-a-new-connector) for [My Budget](https://github.com/reZach/my-budget). Users will use PR while logging into their bank's website and PR will record the buttons and actions the user takes to navigate to their bank's website transaction page. Users will select the transaction data that is on the page. The PR will generate Puppeteer code that programmatically logs into a bank's website and retrieves transaction data.

This code that PR generates will be placed in My Budget's source code, and allow other users of the same bank to pull transaction details automatically.

