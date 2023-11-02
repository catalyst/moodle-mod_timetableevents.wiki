# Timetable Events

The timetable events plugin is an activity module based on mod_label

## Web service

The web service function mod_timetableevents_import_events creates and updates events in the Moodle calendar with the 'mod_timetableevents' component. Currently, only group type events are imported but the plugin will also work with course type events. Details of all parameters can be found in [The API documentation](https://moodle.bbk.ac.uk/admin/webservice/documentation.php#aera_mod_timetableevents_import_events_caption).

The function must be called with a valid wstoken for a user with the mod/timetableevents:import capability in the system context.

Multiple events can be sent in a single web service call. If the idnumber for an event matches that of an event sent previously, the existing event will be updated, otherwise a new one will be created. If an event contains invalid data, it will be skipped but other events sent in the same request will still be processed. The web service will return a report of how many events were created, updated, and any errors encountered.

## Settings

Site settings configure academic terms and various other defaults needed for the course and instance settings.

Course settings can be set manually, or they will automatically be set based on site settings when an instance is added to a course page if the course settings have not been configured. If site settings are not configured course settings cannot be set, nor can an instance be added; in which case an error is displayed to the user and they will be returned to the course page.

## Display

The activity module displays events on the course page inline with teaching activities in the correct section based on a calculate date range. 'Visible groups' mode is set as default for each new event.

If 'No groups' is set, only course events will be displayed for that instance.

The first teaching section is set in the course settings and this is where the date range starts being calculated. A course can be configured to use fortnightly, weekly or daily intervals and may include reading week sections that run for 1 week (fortnightly interval courses only), and excluded sections that are skipped in the date range calculation as if no time has passed.

If the end of an academic term is reached, the end date of that section is adjusted to compensate which may result in a section for a fortnightly course only running for 1 week.

If a user belongs to or can see more than 1 group, a dropdown selector is displayed in each instance so that events for each group can be filtered.

The selected dropdown value is stored in a user preference so the same group is loaded each time they visit the course page. If a student is removed from a group their user preference is reset to the first group they are a member of. If they do not belong to a group their preference is set to 0 so the default date range is used.

## Group overrides

A group date override can be set at course level - all dates for that group will be recalculated based on the start date of the override.

A group also can be set for each instance - in this case only events for that group will be displayed and a visibility restriction is automatically applied so that only members of that group will be able to see the instance. The restriction is only set for new instances and any visibility restrictions must be manually managed after that. A dropdown is not displayed where an instance group override has been set.

A group override can also be set per instance for a group from a different course. In this case only groups that have associated timetable events are available for selection.

A custom date range can also be set for each instance.

## Caching

Date ranges are stored in the mod_info course cache. When adding a new instance, the course settings have been changed, or if the course cache has been cleared, date ranges will be re-calculated.

Date ranges are calculated for every group in the course and assigned to an array element in customdata with the groupid as the key. A default date range is also assigned to an element with a key of 0.

Events are not cached as the data is too volatile and changes throughout the day.

## Backup and restore

The following fields are backed up:

    courseoverride
    name
    intro
    introformat
    groupdid
    startdate
    enddate

The following fields are restored (we do not include group information as this is specific to each course and groups are created dynamically for each course):

    courseoverride
    name
    intro
    introformat
    startdate
    enddate

## Unit tests

Unit test are available to test the date range calculation of each interval type and group date overrides.

## Behat tests

Behat tests are available to test importing events via web service into the calendar, and basic display of events on the course page.