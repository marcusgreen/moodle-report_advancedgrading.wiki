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

## Limitations
It is not designed to deal with assignments with multiple submissions
It does not display scales as text. So if a Fail,Refer,Pass scale was used it would display scores as 1, 2 and 3

