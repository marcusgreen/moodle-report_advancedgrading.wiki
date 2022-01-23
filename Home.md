# Moodle advanced grading report

Covers similar ground to 

https://github.com/pauln/moodle-report_componentgrades

The main reason for development was that the component report was hard to maintain because
of its architecture. This report is designed to be easier to maintain and extend. It should be relatively easy
to extend it to cope with different advanced grading methods.

## Differences 
It displays an html table in the browser with a button for Excel format download

## Features
It includes overall feedback in the summary section.
Javascript sorting of all columns

### Student identifiers 
The identifiers in the right hand side columns are configurable through the site wide settings at 

`/admin/settings.php?section=reportadvancedgrading. `

The default is username, but it can also include

*  First name
*  Surname
*  ID number
*  Email address
*  Groups

![Advanced Grading settings page](https://github.com/marcusgreen/moodle-report_advancedgrading/blob/master/docs/images/advanced_grading_settings.png)

### Supporting other grading methods
I will probably add support for my BTEC grading method at some point. 

https://moodle.org/plugins/gradingform_btec

To use this as an example, it will require a new class file in the classes folder called btec.php which is mainly the databases query logic, a new mustache template file for displaying the table called btec.mustache in the templates folder and a new method file that processes the request in the root of the plugin called btec.php The lib.php file will also need to be modified to ensure the report link is displayed in the drop down menu.
 
## Limitations
It is not designed to deal with assignments with multiple submissions

