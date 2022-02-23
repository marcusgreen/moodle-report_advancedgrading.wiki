Support support for a new advanced grading type can be done by refactoring the files relating to an existing one, e.g. 

`rubric.php, classes\rubric.php and templates\rubric.mustache`

New code will be required in locallib around 

https://github.com/marcusgreen/moodle-report_advancedgrading/blob/a61da71672ef406f25d03277228af86bea2834c2/lib.php#L42

Which works out what the current grading method is and adds a line to the context menu