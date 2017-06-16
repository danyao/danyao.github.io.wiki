This is an unofficial, work-in-progress index of key concepts in [WebKit](webkit.org). Since the official WebKit codebase prefers no comments, I'm collecting this for my own sanity. Being very new to web technology, there are bound to be errors and omissions. Please contribute as you see fit.

TODOs:
- High level overview of the directories
- Entry point for each component

## Core Datastructures
- Ref
- Vector

## WebBackForwardList
The data structure that backs the public `WKBackForwardList` interface.

## WebFrameProxy
The main model that represents a frame in a page.

## WebPageProxy
The main model that represents a page, which can contain multiple frames. Key members:
- [WebFrameProxy](#webframeproxy): represents a single frame
- [WebNavigationState](#webnavigationstate): manages back-forward navigation in this page
- [WebsiteDataStore](#websitedatastore): session data in the page