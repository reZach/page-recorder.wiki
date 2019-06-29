# Outline
This document is meant to outline the architecture for the Page Recorder ("PR"). This document is not meant to go into technical specifics but outline the project as a whole, what it does, and how it should function.

# Function
The function of the PR is to record user actions as they browse and navigate through websites. The user actions that PR records are button clicks, input, radio and select elements that are interacted with by the user. The PR also records the URLs that users visit as they navigate through a website.

The actions that are recorded by PR can be translated into automation-specific code (this would be Puppeteer code, or some other automation library). By using the PR, users can generate code they can run to automate specific tasks.
