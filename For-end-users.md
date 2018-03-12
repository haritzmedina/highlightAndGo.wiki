Description
-----------

Highlight&Go is an extension which supports the data extraction phase of
a Systematic Literature Review (SLR) or Mapping Study (MS). It records
your highlights while reading primary studies, and seamlessly populate
the Google Spreadsheet of your SLR/MS.

Stackeholders
-------------

-   To configure the tool and start working is required at least one
    user (the reviewer). However, following the SLR/MS guidelines
    \[Kitchenham15\] it is recommended to involve multiple users (at
    least one reviewer and one checker to reduce bias) to conduct a data
    extraction process. The tool does not limit the number of
    reviewers/checkers, while it doesn\'t distinguish among users.
-   Only one user need to do the configuration use case. Though, the
    rest of the team must be invited to the spreadsheet and the
    generated hypothesis group (the tool will generate a group and
    invitation link on configuration step).

Features
--------

-   Allows classification of primary studies by using color-coding
    annotation.
-   Supports annotation of primary studies on the web, identified by DOI
    and static URL (for cases without URL redirection), and for ACM,
    ScienceDirect (web version) and Dropbox.
-   Supports monovalued, multivalued and thematic analysis facets
    coding.
-   Supports conflict detection for monovalued and multivalued facets.
-   Allows detection of facets reviewed by multiple reviewers.
-   Supports checking of classification using hyperlinks to the realm
    where the data extraction activity is conducted.
-   Supports validation of classification.

How to use
----------

### Requirements

Reviewers and checkers must have an account in [Google Sheets] and in
[Hypothes.is], and they must use [Google Chrome] as web browser.

Apart from that, it is necessary to install the Chrome Extension
[Highlight&Go] to get started.

### Configuration

The configuration step is the starting point of the data extraction
process. It sets up the required environment and services to initialize
the tool. We presume that the previous phases of the SLR/MS (planning
the review, identify research and study selection) are, at least,
partially done. This presumption implies that the starting point is an
already selected bunch of Primary Studies (PS) and a group of
classification facets.

As we will use Google Sheets as a hub for our classification/revision
process, PS list and classification schema should be defined there. To
initialize the tool it is required that the Google Sheet has a specific
structure. This also ensures a common data structure in all the SLR/MS
conducted, which helps readability and further replicability.

  [Google Sheets]: https://www.google.com/sheets/about/
  [Hypothes.is]: https://web.hypothes.is/
  [Google Chrome]: https://www.google.com/chrome/browser/desktop/index.html
  [Highlight&Go]: https://chrome.google.com/webstore/detail/highlightgo/bihmalipgnlomidlpekdnoohiejppfmo
