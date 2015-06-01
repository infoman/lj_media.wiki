# LJ user page parsing

Possibly need to set a cookie to ensure that the user's page language will not be altered, because there are no parseable classes on that page and we must parse it's text to determine the fields and their values:

```
langpref: "en_LJ/1432818737"
  expires:      "06/07/2015, 08:00:44"
  host:         ".livejournal.com"
  path:         "/"
```

Where the number in cookie value is probably the Unix timestamp when it was set.

# Username validity checking

LiveJournal usernames must not match the following regexp (as I can assume from [this FAQ entry](http://www.livejournal.com/support/faq/127.html)):

```
/(\A[\-_])|([\-_]\z)|([\-_]{2,})|([^a-zA-Z0-9\-_]+)|(.{16,})|(\A\z)/
```

Russian version have some more info than English regarding auto-conversion of certain characters (uppercase letters and dashes), so they must probably be allowed in this gem.

So, the detailed regexp description is:

* must not start with underscore/dash
* must also not end with underscore/dash
* must not contain 2 ore more subsequent underscores/dashes
* must not contain characters other than latin letters, numbers and underscores/dashes
* must not be longer than 15 characters
* obviously must not be empty