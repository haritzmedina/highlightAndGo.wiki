Table of contents
-----------
* [Description](#description)
* [Stackeholders](#stackeholders)
* [Features](#features)
* [How to use](#how-to-use)
  * [Requirements](#requirements)
  * [Configuration](#configuration)
    * [Spreadsheet layout](#spreadsheet-layout)
    * [Primary studies definition](#primary-studies-definition)
      * [PDFs stored in Dropbox](#pdfs-stored-in-dropbox)
    * [Cell layout](#cell-layout)
    * [Apply configuration for the tool](#apply-configuration-for-the-tool)
  * [Mapping](#mapping)
  * [Checking](#checking)
    * [Conflicts](#conflicts)
    * [Data validation](#data-validation)
* [How to modify the data model of the Highlighter (advanced users)](#how-to-modify-the-data-model-of-the-highlighter-advanced-users)
  * [Tags used by the tool](#tags-used-by-the-tool)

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
#### Spreadsheet layout

Primary studies and facets are collected in the GSheet along a certain
pattern. rows stand for primary studies whereas columns correspond to
classification facets (e.g. Asset type, Evolution Activity) or metadata
(e.g. Title, Author, etc):

-   By convention, columns between **Title and Author account for facet
    columns**.
-   A facet becomes multivalued if two columns are created. Highlight&Go
    will add dynamically more columns if required.
-   The range of possible codes for a facet is defined through GSheet
    Data Validation ([defining a list of items]).
    -   The data validation restricts the possible values or codes for
        the classification, the tool will display a button for each
        possible code for the facet.
    -   If not defined a data validation, the tool will move the
        annotated text to the spreadsheet for further thematic analysis
        process.
    -   Those data validations must be defined in the cell below of the
        name of the facet (in the second row of the GSheet, which is
        also the first primary study row).

You can adapt [the sample google spreadsheet] for your mapping study.

#### Primary studies definition

The **Title column** holds a hyperlink to the article. The tool supports
two different kind of identifiers for primary studies:

-   DOI: the common identifier for white literature. Most part of the
    articles have a DOI, and the tool supports a link with the form
    \"<https://doi.org/><DOI>\". DOIs are supported for:
    -   DOI links which send you without redirection to the resource to
        be annotated (a raw PDF or HTML version of the article)
    -   DOI links which send you to ACM portal of the article (and
        includes there a link to the PDF version)
    -   DOI links which send you to ScienceDirect web version of the
        article.
-   URL without redirection: the common identifier for web resources on
    the internet. Gray literature, old articles or some articles can be
    identified by a static URL.

For those which have some kind of redirection, the only solution is just
to store the PDFs in Dropbox (see later). If your Primary Study
selection is done using digital libraries (some of them, ACM or Scopus)
have the possibility to export the results to csv with all the metadata
(DOI, authors, title, etc.). Importing the CSV to the GSheet can reduce
the time required to define PS and its links for Highlight&Go.

  [defining a list of items]: https://support.google.com/docs/answer/186103
  [the sample google spreadsheet]: https://goo.gl/4riiXz

##### PDFs stored in Dropbox

Highlight&Go supports PDFs stored in [Dropbox]. Dropbox, by default,
previews PDFs in [its own previewer]. It is possible to annotate, but
its not suitable to work with. For that, Dropbox allow us to view PDFs
using the native chrome PDF visor (rendering of the raw version of the
PDF) and annotate using the highlighter. To get the raw version of a PDF
requires to be publicly shared:

1.  In dropbox, in the file that we want to share, click on \"Share\"
    button and click on \"Create a link\". We don\'t have to give
    editing permissions for the file, with reading is enough.
2.  The URL should have more or less this format:
    [`https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?dl=0`]
3.  We must change link\'s last parameter from [dl=0 to raw=1]. The
    result will be something like this:
    [`https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?raw=1`]
4.  This is the link we must add to the spreadsheet for further
    classification.

#### Cell layout

Facet columns hold hyperlinks to \"annotation URLs\", i.e. URLs that
refer to the quotes of the primary studies that sustain the code
decision for the facet at hand. Those are generated while annotating.
Reviewers/Checkers can comment (using google sheets comments). Also they
are allowed to modify the spreadsheet cells or modify content as they
wish, but taking into account that those modifications will be
overwritten if you make changes (create or delete) on the annotations
for that facet in that primary study.

#### Apply configuration for the tool

The configuration is as easy as clicking on the Highlight&Go icon while
viewing the google sheet defined for the data extraction. The tool
should start analyzing the spreadsheet and if it is correctly defined it
will generate a Hypothes.is group to start highlighting. If it is not
correctly defined, it will show a message with the error detected, such
as, no Author column found or no facets defined. It is not required to
be defined the primary studies, those can be added dynamically at any
moment during data extraction process.

Highlight&Go does not support yet redefinition or evolution of facets
and codes. For that it is convenient to create a new sheet (with
different name) and start annotating again. See [issue \#8] status.

The configuration step is finished after activating the Highlight&Go
plugin.

  [Dropbox]: https://www.dropbox.com/login
  [its own previewer]: https://drive.google.com/uc?export=view&id=0B8fZiblrWGuGQXJObFR0bTlRN2M
  [`https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?dl=0`]:
    https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?dl=0
  [dl=0 to raw=1]: https://www.dropbox.com/help/desktop-web/force-download
  [`https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?raw=1`]:
    https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?raw=1
  [issue \#8]: https://github.com/haritzmedina/highlightAndGo/issues/8
### Mapping

The mapping is the process where the group of reviewers characterized
primary studies along the different facets, where each facet decision
can be taken at different times.

The classification process can be done using different procedures
\[Kitchenham15\]:

-   Independent extraction by two (or more) reviewers.
-   For a lone researcher, taking a test-retest approach and comparing
    outcomes.
-   For a lone researcher, such as PhD student, engaging a member of the
    supervisor team to extract data for a sample of studies.

Additionally, it is specially recommended for qualitative data, to
extract data working together.

As we mentioned before, Highlight&Go allows user to highlight Primary
Studies\' content. The reviewer, after setting up the tool, will go for
each of the PS by clicking on the link of the Spreadsheet. After
activating the extension button, the extension will allow to start
highlighting content on the article. When user selects some text
content, a left sidebar will be prompted. There will appear the
different facets (and its defined codes) \[See Figure\...\]. For those
facets without any classification codes (thematic analysis ones), a
single button will be displayed. Those buttons are used to categorize
the selected content.

\[Kitchenham15\] distinguishes two data types depending on the nature of
the Systematic Reviews:

-   Quantitative Systematic Reviews: data is most commonly in numerical
    form although it may include some qualitative data relating, for
    example, to the context of a primary study.
-   Qualitative Systematic Reviews and Mapping Studies: data extraction
    and aggregation may be performed iteratively with the classification
    schemes.

Depending on the data type, the result included in the spreadsheet will
be slightly different. If there is a facet with defined categories, the
data shown in the spreadsheet is the code which classifies each PS. For
inductive facets, the text placed on the spreadsheet facet value will be
the highlighted text itself. In addition to the value of the cell, as we
mentioned before, a hyperlink which redirects to point of the
highlighted text is set.

### Checking
#### Conflicts

\[Al-Zubidy17\] states that to reduce bias it is needed a collaboration
among multiple researchers. One of the functionalities detected in this
collaboration process is the support for conflict resolution. Conflict
resolution support is required when multiple reviewers are working on
the same Primary Study and they differ in the classification of the
primary study's facet. During data extraction, if multiple reviewers are
involved, conflicts could arise. A conflict is defined as: when 2 or
more reviewers have discrepancies in the classification of a certain
facet for a certain primary study. Highlight&Go infers from annotations
made by the reviewer team the possible conflicts. Conflicts are detected
for monovalued and multivalued facets, when the selected codes for a PS
are not the same for all the reviewers. It is displayed in red color in
the spreadsheet. The conflict can be resolved deleting the annotations
which belongs to the incorrect coding or just validating the correct
one. This process should be done after an agreement of the
reviewers/checkers.

#### Data validation

The data validation is done by a checking process. There are no rules of
the number of checks required on a SMS/SLR. A terciary study
\[Budgen18\] mentioned that usually secondary studies don't not clear
mentioned the percentage of checks, but it states (as an example) that
5% is very weak. The common procedure is to have more than one
independent reviewers which later on resolve any differences better than
only one reviewer.

To validate a code for a facet in a PS, the user clicking on the link
will go to the paper and the highlighted rationale in Checking mode on
for the tool. When in this mode, data checkers can validate the mappings
so far. Now, the highlighter behaves as a kind of index on top of the
set of highlights conducted for this paper, no matter the reviewer
person. First, checkers can filter out highlights based on the reviewer.
In this way, they can know who did what. Second, highlights are indexed
by facet: click on a code button for the browser to scroll up to
displaying the first paragraph that endorse this code. If this paragraph
pertains to a ring, then click on the paragraphs themselves to move
along the ring. At any moment, the data checker can either validate the
code (right click) or introduce his own code (by moving to the mapping
mode).

How to modify the data model of the Highlighter (advanced users)
----------------------------------------------------------------

There is a manual way to support the evolution of facets/categories. The
data model is consumed directly from Hypothes.is, the facets and
categories are also annotations, which can be edited using Hypothes.is
web page.

In this tutorial it's explained **how to change a monovalued facet to a
multivalued one**. As the data model of Higlight&Go are annotations, it
is possible to change any parameter of the tool by modifying those
annotations (if you are the one who had configured Highlight&Go). Steps
to change a monovalued facet to a multivalued one:

1.  Duplicate the column of the facet you want to set as multivalued
2.  Install [hypothes.is]
3.  Go to hypothes.is group page. For that, go to your profile page in
    Hypothes.is and choose the group you are working on. The name will
    be the same as you gave to the Spreadsheet
4.  Open hypothes.is extension (by clicking the icon)
5.  Choose the group in the top dropdown list (if not already selected)
6.  Clicking on page notes, will be displayed the data model annotations
    (see the Figure)
7.  To change a facet from monovalued to multivalued, just find an
    annotation which his tag is slr:facet:<name_of_the_facet>
8.  Click on edit and add another tag "slr:multivalued"
9.  Saving, the next time you will annotate a primary study with this
    facet, it will be treated as a multivalued facet.

  [hypothes.is]: https://chrome.google.com/webstore/detail/hypothesis-web-pdf-annota/bjfhmglciegochdpefhhlphglcehbmek?hl=en

### Tags used by the tool

-   \"**slr:facet:<name_of_the_facet>**\": to set a facet for the
    highlighter
-   \"**slr:multivalued**\": to set a facet as multivalued
-   \"**slr:inductive**\": to set a facet as inductive coding for
    further thematic analysis
-   \"**slr:code:<name_of_the_code>**\": to set the name of a code
    (codes annotations always required to be related with a certain
    facet using \"**slr:isCodeOf:<name_of_the_facet>**\" tag
-   \"**slr:spreadsheet**\": it is used to define which one is the
    google spreadsheet. This tag contains a body with 2 parameters (in
    [yaml] format).
    -   **spreadsheetId**: the id of the google sheet in google drive.
        In the example below:
        *1MfznSKgUMP\_B19l\_8lFKu1I9-UNP0cpfby9MHuwzbAg*
    -   **sheetId**: the id of the sheet where the data extraction is
        conducted in, look for gid param in the URL of the spreadsheet.
        In the example below: *679246049*

  <https://docs.google.com/spreadsheets/d/1MfznSKgUMP_B19l_8lFKu1I9-UNP0cpfby9MHuwzbAg/edit#gid=679246049>

  [yaml]: http://yaml.org/