# User Guide for report/advancedgrading

## Introduction

The **Advanced Grading Report** provides instructors and administrators with detailed tools to review, refine, and export grading data across activities and courses. This guide covers installation, configuration, and effective use of the report.

## Prerequisites

- A working Moodle instance (version 3.5 or later recommended).
- Appropriate role capability (typically Teacher, Course Manager, or Site Administrator) to view and manage grades.

## Installation

1. Copy the plugin folder into the `report` directory of your Moodle codebase:

   ```bash
   cp -r advancedgrading /path/to/moodle/report/
   ```

2. Navigate to **Site administration > Notifications** to trigger the plugin installation.

## Configuration

After installation, adjust settings:

1. Go to **Site administration > Plugins > Reports > Advanced grading**.
2. Configure default filters, export formats (CSV, Excel), and time window options.

## Using the Advanced Grading Report

### Accessing the Report

1. Log in with a user role that has grading permissions.
2. Navigate to **Course administration > Reports > Advanced grading** (or use the Site administration menu for a site-wide view).

### Report Layout

- **Filter panel**: Narrow results by course, activity, user, date range, or grading status.
- **Data table**: Shows activity name, student name, grade, grading date, and comments.
- **Export buttons**: Export the current view in CSV or Excel format.

### Grading Workflow

1. Apply filters to select grades for review.
2. Click **Refresh** to update the data table.
3. Use inline comments or grading interface links for detailed feedback.
4. Export results for offline analysis or record-keeping.

## Advanced Options

- **Bulk adjustments**: Select multiple grade entries and apply fixed adjustments or percentage curves.
- **Custom reports**: Define and save custom filter sets for recurring use.
- **Audit logs**: Track grading changes with timestamps and user identifiers.

## Troubleshooting

| Issue                                  | Solution                                               |
|----------------------------------------|--------------------------------------------------------|
| Report shows no data                   | Verify date filters and user/course selections.        |
| Exported file fails to open            | Ensure compatible spreadsheet software (Excel, LibreOffice). |
| Permissions error accessing the report | Check role capabilities under **Site administration > Users > Permissions**. |

## Support and Contributions

For help, questions, or to contribute enhancements:

- Visit the official Moodle plugin repository.
- Open an issue or submit a pull request on GitHub.
- Join the Moodle community forums for peer support.
