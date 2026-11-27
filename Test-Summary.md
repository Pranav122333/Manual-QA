# Test Summary

**Module tested:** Login
**Date:** 27-Nov-2026
**Environment:** Chrome 158.0.8127.37, Windows

**Total test cases:** 9
**Passed:** 7
**Failed:** 2
**Blocked:** 0

**Defects logged:** 2 (both Low priority — see bug-reports/)

**Key observation:** After logout, pressing the browser Back button briefly shows a cached 
"logged in" page, but the server session is correctly ended (verified by attempting cart/product 
actions, which correctly showed logged-out state). This is a minor UI caching issue, not a security bypass.

**What I'd test next:** Cart and checkout flows, signup validation, and API-level checks with Postman.
