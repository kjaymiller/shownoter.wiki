This page lists some issues that unfortunately Shownoter will not be able to address.

### Invalid URLs May Cause Weird Results
Some ISPs will redirect invalid urls to a page that states that the url was not found along with other content.  This can affect the results that shownoter returns.

### Links are Correct but is not Detected with Shownoter
Shownoter gathers the page title from the content of a page using the requests module.  If it performs a request and gets a result with a status code other than success (200) it will ignore the link considering it invalid.

