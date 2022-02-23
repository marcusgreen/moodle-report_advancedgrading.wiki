Support for a new advanced grading type can be done by refactoring the files relating to an existing one, e.g. 

`rubric.php, classes\rubric.php and templates\rubric.mustache`

New code will be required in locallib around 

https://github.com/marcusgreen/moodle-report_advancedgrading/blob/a61da71672ef406f25d03277228af86bea2834c2/lib.php#L48

Which works out what the current grading method is and adds a line to the context menu.

So after

```php  
  
 case 'rubric':
            $url = new moodle_url('/report/advancedgrading/rubric.php', 
                array('id' => $cm->course, 'modid' => $cm->id));
            $navigation->add(get_string('rubricgrades', 'report_advancedgrading'), 
                $url, navigation_node::TYPE_SETTING, null,
                    'rubricgrades');
```


You would add
```php
 break;  
 case 'mygrademethod':
            $url = new moodle_url('/report/advancedgrading/mygrademethod.php', 
                array('id' => $cm->course, 'modid' => $cm->id));
            $navigation->add(get_string('mygrademethod', 'report_mygrademethod'), 
                $url, navigation_node::TYPE_SETTING, null,
                    'mygrademethod');
```

Also add new strings to the language file here

https://github.com/marcusgreen/moodle-report_advancedgrading/tree/main/lang/en

