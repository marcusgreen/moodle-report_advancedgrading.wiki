# Moodle advanced grading report

The code is here 
https://github.com/marcusgreen/moodle-report_advancedgrading

And is not available from the Moodle plugins databases yet

Report on assignments that have been graded using the advanced grading methods, Rubric or Marking Guide.
Shows a breakdown of the grades and comments.

Covers similar ground to 

https://github.com/pauln/moodle-report_componentgrades

The Rubric and Marking Guide reports can be reached from the course page by clicking on an assignment and selecting 
from this menu. The menu option shown will depend on the grading method of the assignment.

![Link in the context menu](https://github.com/marcusgreen/moodle-report_advancedgrading/blob/main/docs/images/advancedgrading_report_menu.png)

![Screenshot of the report](https://github.com/marcusgreen/moodle-report_advancedgrading/blob/main/docs/images/advanced_grading_guide_report.png)


The main reason for development was that the component report was hard to maintain because
of its architecture. This report is designed to be easier to maintain and extend. It should be relatively easy
to extend it to cope with different advanced grading methods. The Excel and CSV export is directly from the html
table so no knowledge of the phpoffice API is required for development. It includes phpunit and behat tests.


## Differences 
It displays an html table in the browser with buttons for Excel or CSV format download

## Features
It includes overall feedback in the summary section.
Javascript sorting of all columns (using the datatables library https://github.com/DataTables/DataTables)

### Student identifiers 
The identifiers in the left hand side columns are configurable through the site wide settings at 

`/admin/settings.php?section=reportadvancedgrading. `

The default is username, but it can also include

*  First name
*  Surname
*  ID number
*  Email address
*  Groups

![Advanced Grading settings page](https://github.com/marcusgreen/moodle-report_advancedgrading/blob/main/docs/images/advanced_grading_settings.png)

 
## Limitations
It is not designed to deal with assignments with multiple submissions

