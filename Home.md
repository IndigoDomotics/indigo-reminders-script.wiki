Reminders AppleScript
=====================

This script (**Reminders.scpt**) was created in order to make the macOS
Reminders App more easily scriptable from other languages. Specifically,
it was designed to be used in conjunction with py-applescript, a Python
module that makes calling AppleScript from a Python script very Pythonic.

### Usage

Download the latest release from the releases tab in the repo. Once you've got
it downloaded to your Mac, move the `Reminders.scpt` AppleScript file to
some safe, permanent location. We recommend that you put them here:

[INDIGO INSTALL DIR]/Scripts

where [INDIGO INSTALL DIR] is equal to the appropriate installation directory
for your version of Indigo. For Indigo 7, the install directory is:

`/Library/Application Support/Perceptive Automation/Indigo 7`

Then you can take a look at the `reminders-test.py`
file that was also in the repo for examples of how to load and call the
script. That script has logic at the top that will help guarantee that
the script will always run from the right place even when you upgrade
to a newer major version. That's why we recommend that you install it
to the above location.

**Note**: when you add an Indigo Python script that runs this AppleScript,
you will most likely get an authorization prompt the first time it runs.
This is Apple's way of attempting to protect you from big bad nasty
people and scripts. It will just stall if there's nobody there to
click the button. To avoid any issues, you should run the script from
the Mac Client at least once before deciding everything is just going
to work. That will induce the prompt which you can then accept. It
**_should never_** prompt you again, but of course as Apple tightens it's
grip on everything you do on your Mac you never know...

The script exposes the following handlers which can be called from Python
via py-applescript (or from AppleScript, though that's probably only
useful for testing).

### `makeNewReminder(reminder_record)`

This handler will create a Reminder with the properties passed in via an
AppleScript record. If calling from py-applescript, a Python dictionary
would be passed in which would automatically be converted to an
AppleScript record.

`reminder_record` contains the following data:

| Key | Type | Required |Description  |
|:----|:-----:|:---------:|:---|
| title | string | required | The title for the reminder. |
| destination_list | string | required | The list in which to put the new reminder. |
| destination_account | string | optional | The account in which the above list resides. The default is the first account in the Reminders app or the account that's set specifically in the setDefaultAccountName handler. |
| due_date | date | optional | An AppleScript date object<sup>1</sup> to use as the due date. The default is no due date. |
| notes | string | optional | This string will be inserted into the Notes field for the reminder.  |
| priority_string | string | optional | The priority to set the reminder to. Possible values are: "none" (default), "high" "medium" "low". |

<sup>1</sup> The py-applescript module will convert Python datetime objects to
AppleScript date objects automatically.

###### Return Value
The handler returns a record (converted to a Python dictionary by
py-applescript) that can contain the following:

| Key     | Type    | Description                 |
|:--------|:--------:|:----------------------------|
| success | boolean | Indicates whether the call was successful or not. |
| reminder_id | string | The id for the new reminder. Only present if success is true. |
| reason | record | An AppleScript record is returned with `error_number` which is the AppleScript error number that occurred, and `error_message` which is the textual error message. Only present if success is false. |

### `completeReminder(completion_record)`

This handler will mark a Reminder as completed, including updating the
completion date. It can also optionally delete the reminder which is
is useful since reminders that aren't specifically deleted hang around
forever.

`completion_record` contains the following data:

| Key | Type | Required |Description  |
|:----|:-----:|:---------:|:---|
| reminder_id | string | required | The is of the reminder (returned from the `makeNewReminder` call). |
| delete_reminder | boolean | optional | Indicates whether to delete the reminder after it's marked as completed. The default is `false`. |

###### Return Value
The handler returns a record (converted to a Python dictionary by
py-applescript) that can contain the following:

| Key     | Type    | Description                 |
|:--------|:--------:|:----------------------------|
| success | boolean | Indicates whether the call was successful or not. |
| reminder_id | string | The id for the completed reminder. Only present if success is true. |
| reason | record | An AppleScript record is returned with `error_number` which is the AppleScript error number that occurred, and `error_message` which is the textual error message. Only present if success is false. |

### `deleteReminder(identifier)`

This handler will delete the specified Reminder which is useful since
reminders that aren't specifically deleted hang around forever.

`identifier` is the Reminders App internal AppleScript ID (what's in the
replies to the above handlers).

###### Return Value
The handler returns a record (converted to a Python dictionary by
py-applescript) that can contain the following:

| Key     | Type    | Description                 |
|:--------|:--------:|:----------------------------|
| success | boolean | Indicates whether the call was successful or not. |
| reminder_id | string | The id for the deleted reminder. Only present if success is true. |
| reason | record | An AppleScript record is returned with `error_number` which is the AppleScript error number that occurred, and `error_message` which is the textual error message. Only present if success is false. |

### `setDefaultAccountName(account_name)`

This handler will set the default account for all subsequent `makeNewReminder`
calls (until it's changed).

`account_name` is a string containing the name of the account to set as
default.

###### Return Value
The handler returns a record (converted to a Python dictionary by
py-applescript) that can contain the following:

| Key     | Type    | Description                 |
|:--------|:--------:|:----------------------------|
| success | boolean | Indicates whether the call was successful or not. |
| account_name | string | The account name. Only present if success is true. |
| reason | record | An AppleScript record is returned with `error_number` which is the AppleScript error number that occurred, and `error_message` which is the textual error message. Only present if success is false. |

### `getDefaultAccountName()`

This handler will get the default account name string.

###### Return Value

The handler returns the name of the default account as a string.

Example Scripts
===============

There are also two example scripts in this repo: **reminders-test.py** and
**RemindersTest.scpt**. The first is a script that has some simple examples
of calling the script using py-applescript. The latter contains simple
examples of calling this script from another AppleScript (and is used
more for testing changes).

**Note**: both script will need to be edited
to include the full path to the `reminders.scpt` file once you've downloaded
them (or optionally you can just put a symlink to the `reminders.scpt` file
at the root level of your hard drive).


