# Domain Model

* Workshop - _represents main entity, event itself_
   * Title - Text - _workshop's name for easier identification_
   * School - Text - _name or other description of school_
   * Address - Text - _school address or geo location_
   * Information - Text - _additional information about the event, formatted text is expected_
   * Scheduled - Timestamp - _date of event_
   * Deadline - Timestamp - _deadline for attendees sign up_
   * Status - Draft | New | Prepared | Done - _current workshop state_
   * Organiser - Reference to User - _user who had created the event_
   * Lecturers - Array Of Lecturers - _list of selected lecturers for the event_
   * Reports - Array of Reports - _list of filled reports_

* Lecturer - _selected event attendant_
   * Role - StoryTeller | Scholar - _lecturer role at the event_
   * Status - Offered | Accepted | Declined | Approved - _status of lecturer according to the event_
   * Resolved - Timestamp - _date of acceptance, approvement or declinement - last significant change_
   * ResolvedBy - Reference to User - _last significant change actor_
   * User - Reference to User - _application user_
   * Workshop - Reference to Workshop

* Report - _workshop report_
   * Title - Text
   * Information - Text
   * User - Reference to User
   * Workshop - Reference to Workshop

* User - _application user_
   * Name - Text - __
   * Email - Text
   * Roles - Array of (StoryTeller | Scholar) - _available roles_
   * Enabled - bool
   * Administrator - bool
   * Organiser - bool

* Credentials
   * User - Reference to User
   * Type - Google | Password
   * Value - Text

# Use Cases
* Actors
   * Administrator - user with flag Administrator
   * Organiser - user with flag Organiser
   * Lecturer - user with one or both Lecturer Roles - StoryTeller and/or Scholar

_Blocked User can't login to the system or be selected as Lecturer for workshop._

## UC01 - Login using Password
actors: any

1. user opens `~/password` page
2. application recognise unauthenticated user and offers authentication using password
3. user fills out username and password, and tries to sign in
4. if succeed, user is redirected to home page

alternates:
* _2b. user is already authenticated and is redirected to homepage_
* _4b. user authentication has failed, application shows error message and goes back to step 3._

## UC02 - Login using Google account

actors: any

1. user opens any application page (excluding `~/password` and `~/logout`)
2. application recognise unauthenticated user, shows message and redirects to google authentication
3. after user successfully authenticate, google redirects user back to previous application page with token
4. application checks token, and tries to link it with user
5. user is found and successfully logged in

alternates:
* _2a. user is already authenticated_
* _3a. user is not authenticated and stays at google login page_
* _4a. token was planted, user is redirected back to google login page_
* _4b. user was successfully authenticated but is blocked or not found in system, application shows message_

## UC03 - Setup G Suite connection

actor: administrator, prerequisites: UC01 or UC02

1. user navigates to settings page
2. fills out all the necessary settings (customer, domain, ...)
3. administrator saves settings

## UC04 - User synchronisation

actor: administrator, prerequisites: UC03

1. user navigates to settings page
2. opens user synchronisation
3. application loads all accessible users and shows changes (disables removed users, checks roles and other information)
4. user makes additional changes if needed
5. all users are saved in one batch

alternates:
* _3a. no users are found, synchronisation ends_
* _5a. technical error prevents saving, an error is shown_