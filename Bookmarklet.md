## A simple bookmarklet to get into edit mode

Click the link below, then drag the "EDIT" link on that page into your toolbar. Now you'll be able to navigate to any Clay page and click that bookmarklet to open edit mode on that page.

[Click Here](https://nymag.github.io/clay-kiln/index.html)

**NOTE:** You don't need the bookmarklet to get into edit mode nowadays. On any Clay page you can hold <kbd>shift</kbd> and type <kbd>C L A Y</kbd>. Also, if you're already logged in, you can hit the "Edit" button in the toolbar to edit the page you're on.

We're keeping a link to the bookmarklet here for people who still prefer it to the other two options. It should continue working for the foreseeable future.

## A simple bookmarklet to quickly view article data

[Drag and drop into your bookmarks](javascript:void%20function()%7Bvar%20o%3Ddocument.getElementsByTagName(%22article%22)%5B0%5D.getAttribute(%22data-uri%22),t%3Dnew%20URL(window.location.protocol%2B%22//%22%2Bo)%3Bwindow.location.port%26%26(t.port%3Dwindow.location.port)%3Bvar%20n%3Dwindow.open(t.href,%22_blank%22)%3Bn.focus()%7D()%3B)