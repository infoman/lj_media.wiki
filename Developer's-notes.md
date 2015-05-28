# LJ user page parsing

Possibly need to set a cookie to ensure that the user's page language will not be altered, because there are no parseable classes on that page and we must parse it's text to determine the fields and their values:

```
langpref: "en_LJ/1432818737"
  expires:      "06/07/2015, 08:00:44"
  host:         ".livejournal.com"
  path:         "/"
```

Where the number in cookie value is probably the Unix timestamp when it was set.