# Roadmap for Kiwix for iOS & macOS
Sorted by priority.

Features will be implemented on iOS first, unless otherwise noticed. Listed feature / updates here are not guaranteed to come true.

1. New Library
  - user subscribe to a book (utilizing id that presist between different versions of zim file)
  - update subscribed books automatically (refresh library, and download new zim file in the background, w/o launching app)
  - library.xml add label for nopic and index
  - filter books based on lang and book type
  - make use of NSURLSession's discrepancy feature (download right now or let the system schedule download)
  - all these feature means we need a new UI
2. Search
  - [x] embedded index in zim folder (alpha)
  - [ ] search term logic in xapian search (and, or, not)
3. Maps
  - show articles near me
  - show where an article is if article has geo tag
4. Swift 3
  - refactors. Syntax error fix and fixes and more fixes
5. CoreSpotlight
  - index bookmarks
  - index local books
6. iOS 10 enhancements
  - map extension
  - home screen widgets
  - Adapting to true tone display
  - and more
7. https (**Reminder: All apps submitted after Jan 1st, 2017 will have to use https only**)
  - library.xml
  - all subdomains of kiwix.org
  - figure out a solution for zims hosted by your.org
8. CSS (not in kiwix clients)
  - use view port for different device types
  - fix all those table and image layout issues
  - finally remove javascript style adjustment in iOS app
9. Indexing
  - continue sanitize output from omega html parser, remove things like reference, see also, whatnot, references
  - snippet cut off in proper places (they cut off at mid sentence now)
  - maybe index in mwoffliner (use js replacing omega html parser), so we dont have to add no index comments all over htmls
10. macOS app
11. External link handle enhancement
12. watchOS app? not sure
13. An internal link preview system