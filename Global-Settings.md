There are currently two global settings available to help you control how Badges functions on your forum.

## Disable Email Notifications Globally
**Default**: `Disabled (Unchecked)`

Toggling this setting on will prevent emails from being sent to your users when they are awarded a badge via cron.

**_Enabling this function will override your users preferences - disabling all emails (for badges)._**


## Cron Activity Interval
**Default**: `2 Hours`

**Intervals Available**: `15 Minutes`, `30 Minutes`, `45 Minutes`, `1 Hour`, `2 Hours`, `3 Hours`, `6 Hours`, `12 Hours`, `1 Day`, `2 Days`, `3 Days`, `4 Days`, `5 Days`, `6 Days`, `1 Week`, `2 Weeks`, `Disabled`

Changing this interval increases or decreases the scope of users that will be checked for parameters which would trigger a condition awarding a badge. 

_The longer the duration, the bigger the impact on performance._

**Disabling the activity interval is not recommended as it will search your entire user database whenever the cron is triggered.**

## Sort Order
**Default**: `Most Recent Badges`

**Options Available**: `Most Recent Badges`, `Random`, and `Disabled`

Changing this setting will affect how badges are displayed on your forums. Users must manually feature their own badges (if they wish), otherwise you define how the badges will display.

These parameters are controlled by the users permissions (including how many to display)