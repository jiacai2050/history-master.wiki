
## Transition type

This describes how the browser navigated to a particular page. For example, "link" means that the browser navigated to the page because the user clicked a link.

| Transition type|Description |
| ---------|--------- |
| link|The user got to this page by clicking a link on another page. |
| typed|The user got this page by typing the URL in the address bar. Also used for other explicit navigation actions. See also [generated](https://developer.chrome.com/extensions/history#tt_generated), which is used for cases where the user selected a choice that didn't look at all like a URL. |
| auto_bookmark|The user got to this page through a suggestion in the UI — for example, through a menu item. |
| auto_subframe|Subframe navigation. This is any content that is automatically loaded in a non-top-level frame. For example, if a page consists of several frames containing ads, those ad URLs have this transition type. The user may not even realize the content in these pages is a separate frame, and so may not care about the URL. see also [manual_subframe](https://developer.chrome.com/extensions/history#tt_manual_subframe). |
| manual_subframe|For subframe navigations that are explicitly requested by the user and generate new navigation entries in the back/forward list. An explicitly requested frame is probably more important than an automatically loaded frame because the user probably cares about the fact that the requested frame was loaded. |
| generated|The user got to this page by typing in the address bar and selecting an entry that did not look like a URL. For example, a match might have the URL of a Google search result page, but it might appear to the user as Search Google for .... These are not quite the same as [typed](https://developer.chrome.com/extensions/history#tt_typed) navigations because the user didn't type or see the destination URL. See also [keyword](https://developer.chrome.com/extensions/history#tt_keyword). |
| auto_toplevel|The page was specified in the command line or is the start page. |
| form_submit|The user filled out values in a form and submitted it. Note that in some situations — such as when a form uses script to submit contents — submitting a form does not result in this transition type. |
| reload|The user reloaded the page, either by clicking the reload button or by pressing Enter in the address bar. Session restore and Reopen closed tab use this transition type, too. |
| keyword|The URL was generated from a replaceable keyword other than the default search provider. See also [keyword_generated](https://developer.chrome.com/extensions/history#tt_keyword_generated). |
| keyword_generated|Corresponds to a visit generated for a keyword. See also [keyword](https://developer.chrome.com/extensions/history#tt_keyword). |


Copied from [chrome.history API doc](https://developer.chrome.com/extensions/history#type-TransitionType).
Firefox is [compatiable](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/history/TransitionType) with this table.