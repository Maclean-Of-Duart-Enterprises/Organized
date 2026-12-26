Organized 1.1.7

Developed by Maclean Of Duart Enterprises

Organize your life, manage your time, plan your activities and maintain control over your information.

<img width="2172" height="724" alt="1000081144" src="https://github.com/user-attachments/assets/c5a058ff-8fbb-462e-951e-be48f672d67b" />


Organized is a comprehensive, open-source personal organization and productivity application that combines daily schedules, alarms, calendars, notes, shopping lists, calculators, practical utilities, Focus management, customizable interfaces, local security and cross-platform backup systems into a single application.

Organized is designed for independent, local-first operation without mandatory cloud services, user accounts, advertising, analytics or tracking.

1. Application information

- Application name: Organized
- Current version: 1.1.7
- Android version code: 18
- Developer: Maclean Of Duart Enterprises
- Android application ID: com.macleanofduartenterprises.com
- License: GNU Affero General Public License v3.0 only (AGPL-3.0-only)
- Website: https://macleanofduartenterprises.com
- GitHub: https://github.com/Maclean-Of-Duart-Enterprises/Organized

Supported platforms

- Android 11 and newer
- Ubuntu
- Debian
- General Linux distributions
- Microsoft Windows

The Android application uses Kotlin and native Android components. The desktop application uses Python and Tk-based graphical components, with an interface adapted specifically for desktop and laptop computers.

Android and Ubuntu editions have been successfully compiled and operated on the developer's devices.

<img width="1672" height="941" alt="1000081145" src="https://github.com/user-attachments/assets/29ae98ef-8b6f-4670-9d77-a59e35138308" />


2. Home dashboard

The Home page provides a centralized overview of personal information, upcoming activities, frequently accessed pages and daily responsibilities.

Date and time

- Live local clock.
- Current date display.
- Optional clock visibility.
- Optional date visibility.
- Optional seconds display.
- Configurable time formatting.
- Configurable date formatting.
- Support for local time-zone changes.
- Automatic updates as the date and time change.

Customizable page shortcuts

Users can personalize their Home page by selecting which application pages appear as shortcuts.

- Pin and unpin application pages.
- Customize shortcut names.
- Customize shortcut emoji and icons.
- Rearrange shortcut positions.
- Access frequently used pages directly from Home.
- Retain access to unpinned pages through the navigation menu.
- Configure the default application startup page.

Home appearance

- Custom background photographs.
- Custom background colors.
- Color-wheel selection.
- Restore default background.
- Independent application palette and Home background settings.
- Configurable text appearance.

Pinned information

Pin important information directly to the Home dashboard, including:

- Individual notes.
- Calendar events.
- Shopping lists.
- Application page shortcuts.

Pinned information remains accessible independently of the date on which it was created or scheduled.

Notes pinned to Home are managed separately from notes pinned within the Notes page.

Daily agenda

The daily agenda provides an overview of activities associated with the current local date.

It includes:

- Scheduled calendar events.
- All-day events.
- Multi-day events overlapping the current date.
- Recurring calendar occurrences.
- Notes specifically planned for today.
- Completed-event indicators.

Cancelled events are excluded from the daily agenda.

Users can create notes planned for the current day directly from Home.

Optional Daily Schedule panel

Display the main Daily Schedule profile directly on Home.

- Read-only overview of today's routine.
- Automatically follows the designated main schedule.
- Displays applicable tasks and scheduled times.
- Independent visibility setting.
- Does not change task alarm configurations.

Daily Insights

Daily Insights combines information from several Organized systems into one consolidated daily planning panel.

It includes:

- Today's calendar events.
- All-day calendar activities.
- Timed appointments.
- Main Daily Schedule tasks.
- Tasks with disabled alarms.
- Notes planned for the current date.
- Completed-event indicators.

All-day activities appear before timed activities, followed by date-only planned notes.

Expired notes, protected note content and cancelled events are excluded where applicable.

Daily Insights can be enabled or disabled under:

Settings → Pages → Home

In version 1.1.7, Daily Insights appears at the bottom of Home, beneath the pinned notes, events and shopping lists.

The in-app Daily Insights panel and Android launcher Daily Insights widget are independently configurable.

3. Daily Schedule

The Daily Schedule system provides reusable daily and weekly routines with independent task alarms.

It is suitable for personal routines, work schedules, study schedules, family responsibilities, prayer schedules, exercise routines and other recurring activities.

Multiple schedule profiles

Create and maintain independent schedule profiles.

- Create new schedule profiles.
- Rename existing profiles.
- Switch between profiles.
- Delete unwanted profiles.
- Designate one profile as the main schedule.
- Maintain independent tasks within each profile.
- View alternative schedules without changing the main alarm profile.

The main schedule determines which profile supplies active task alarms and applicable Home information.

Task management

Each scheduled task can contain:

- Task title.
- Additional notes or instructions.
- Scheduled time.
- Selected weekdays.
- Individual alarm enablement.
- Alarm lead time.
- Alarm duration.
- Alarm sound.
- Vibration configuration.

Tasks can be added, edited and deleted independently.

Compact schedule presentation

The Android Daily Schedule uses a compact, single-row task presentation.

Each task displays its scheduled time, title or description and alarm status.

- Bell indicator for enabled alarms.
- Muted-bell indicator for disabled alarms.
- Early alarm information when configured.
- Horizontally scrollable long descriptions.
- Direct access to task management controls.

The desktop edition adapts the schedule to wider computer displays with dedicated task-management buttons and profile controls.

Independent alarm configuration

Each task supports its own alarm settings.

- Alarm enabled or disabled.
- Selected repeat weekdays.
- Alarm lead time from 0 to 1,440 minutes.
- Custom ringing duration from 1 to 600 seconds.
- Default alarm sound.
- Installed Android alarm sound selection.
- Silent alarm option.
- Optional vibration.

An alarm can be configured to activate at the scheduled task time or in advance.

Alarm sound availability depends on the operating system and installed audio resources.

Schedule exports

Export schedules for printing, sharing, archiving or viewing outside Organized.

Supported formats include:

- TXT text documents.
- PDF documents.
- PNG images.

Android supports compact daily and weekly schedule exports based on the selected profile.

PDF schedules are formatted onto a single A4 portrait page. PNG exports use a single image, while TXT exports use compact task listings.

Android visual schedule exports incorporate applicable appearance settings, including fonts, backgrounds, cards and contrast colors.

Very dense schedules may require smaller text to fit on a single page.

4. Alarm and reminder system

Organized incorporates a dedicated Android alarm system for scheduled tasks.

Android full-screen alarms

When an alarm activates, Organized can display a dedicated alarm interface containing:

- Current time.
- Scheduled task time.
- Task title.
- Task notes.
- Dismiss control.
- Five-minute snooze.
- Ten-minute snooze.
- Stop-all control when multiple alarms are queued.

The alarm activity can wake the display and appear over the secure lock screen without unlocking the device.

Alarm playback

- Individual task alarm sounds.
- Repeating sound playback during the configured duration.
- Optional vibration.
- Automatic stopping when the configured duration expires.
- Manual dismissal.
- Snooze functionality.
- Foreground media-playback service during active ringing.

The ringing service does not need to operate continuously when no alarm is active.

Multiple simultaneous alarms

When multiple task alarms activate together, Organized queues the alarms and processes their individual configurations.

- Independent ringing durations.
- Independent sound and vibration settings.
- Individual dismissal.
- Protection against stale alarm controls affecting subsequent alarms.
- Stop-all functionality for the active and queued ringing sessions.

Queued alarms may ring later than their original scheduled times.

Alarm restoration

Android schedules are recalculated following supported system events, including:

- Device reboot.
- Application replacement or update.
- System time changes.
- Time-zone changes.

Ordinary scheduled alarms are restored as appropriate. Previously scheduled snoozes are not restored after reboot or force-stop.

Desktop alarms

The Ubuntu, Linux and Windows editions include an in-process alarm scheduler and a dedicated topmost alarm interface.

Desktop alarm functionality includes:

- Scheduled task monitoring.
- Alarm notification windows.
- Dismissal.
- Five-minute snooze.
- Ten-minute snooze.
- Configurable alarm duration.

The desktop application generally needs to remain running for its scheduler to operate. Desktop alarms do not reproduce Android's native AlarmManager, lock-screen or foreground-service architecture.

Alarm permissions and limitations

Android alarm delivery depends on relevant operating-system permissions and settings.

For reliable operation, enable applicable permissions for:

- Notifications.
- Exact alarms.
- Full-screen alarms.
- Foreground alarm playback.

Battery restrictions, force-stopping the application, device shutdown, Do Not Disturb settings and revoked permissions can affect alarm delivery.

Organized does not bypass Android's secure lock screen or system audio restrictions.

5. Calendar

Organized includes a comprehensive local calendar system supporting individual appointments, recurring activities, reminders and calendar-file interoperability.

Calendar views

Five calendar viewing modes are available:

- Day.
- Week.
- Two weeks.
- Month.
- Year.

Users can navigate between dates and periods using previous, next, today and date-selection controls.

Interactive calendar navigation

- Select individual dates.
- View events associated with a selected date.
- Display the selected-date agenda beneath the calendar.
- Open the dedicated Day view using Go To Day View.
- Navigate between months.
- Navigate between years.
- Select dates directly from calendar grids.
- View event previews and event counts.
- Access individual event-management controls.

Selecting a date in the broader calendar views does not require immediately leaving the current calendar view.

Calendar events

Individual events support:

- Event title.
- Start date.
- Start time.
- End date.
- End time.
- Additional notes.
- All-day event configuration.
- Multi-day events.
- Event reminders.
- Event status.
- Home pinning.

Events can be created, viewed, edited, exported and deleted.

Event statuses

Organized supports event states including:

- Scheduled.
- Completed.
- Cancelled.

Completed events remain identifiable in calendar and planning views.

Cancelled events can be hidden or displayed according to applicable calendar settings.

Recurring events

Create reusable recurring event series.

Native recurrence options include:

- Weekly.
- Every two weeks.
- Monthly.
- Quarterly.
- Semiannually.
- Annually.

Recurring events support an inclusive selected end date and a maximum recurrence horizon of five years from the series start.

The ICS importer additionally recognizes supported daily recurrence rules.

Recurring event management

- Edit an individual occurrence.
- Edit an entire recurring series.
- Delete an individual occurrence.
- Delete an entire series.
- Retain excluded occurrences.
- Preserve detached and individually modified occurrences.
- Regenerate remaining occurrences when applicable series settings change.
- Preserve occurrence-specific pinning and reminder information.

Deleting an individual occurrence does not require deleting the entire recurring series.

Multiple event reminders

Calendar events support multiple independently configured reminders.

- Reminder date.
- Reminder time.
- Individual enablement.
- Multiple reminders for one event.
- Imported relative reminder offsets.
- Imported absolute reminder times where supported.

Android calendar reminders are delivered through high-priority notifications.

Calendar reminders are separate from the full-screen Daily Schedule ringing system.

6. ICS calendar import and export

Organized supports the standard iCalendar ".ics" file format for transferring calendar information between compatible applications.

ICS import

Import calendar files directly through the local file-selection interface.

Supported ICS information includes:

- Standard VEVENT records.
- Event titles.
- Event descriptions.
- Start and end times.
- Date-only events.
- All-day events.
- Event durations.
- Local timestamps.
- UTC timestamps.
- Recognized IANA time zones.
- Location and URL information.
- Supported recurring event rules.
- Recurrence exclusions.
- Individual recurrence overrides.
- Supported VALARM reminders.
- Escaped text.
- Folded calendar lines.

Recurrence compatibility

The ICS importer recognizes supported recurrence structures, including:

- Daily recurrence.
- Weekly recurrence.
- Biweekly recurrence.
- Monthly recurrence.
- Quarterly recurrence.
- Semiannual recurrence.
- Annual recurrence.
- Monthly ordinal weekdays.
- Negative ordinal weekdays, such as the last Sunday of a month.
- Supported COUNT and end-date restrictions.
- EXDATE exclusions.
- Supported RECURRENCE-ID overrides.

For example, supported imported events can repeat on the first, second, third, fourth, fifth or last specified weekday of a month.

Missing fifth-weekday occurrences are skipped rather than incorrectly placed on another date.

Duplicate prevention

Calendar import uses stable identifiers derived from event UIDs.

- Existing recognized events are skipped rather than automatically overwritten.
- Previously exported Organized event identifiers can be recognized.
- Importing the same supported calendar again reduces duplicate creation.
- Import summaries provide information about imported and skipped records.

Calendar export

Export individual events, selected events, calendar periods or complete calendar information using the available export controls.

Supported formats include:

- ICS.
- TXT.
- PDF.

Recurring calendar exports contain expanded individual occurrences rather than relying exclusively on recurrence-rule interpretation by another application.

This helps preserve excluded dates and individually edited occurrences.

ICS compatibility limitations

Organized implements a substantial subset of iCalendar functionality but is not a complete RFC 5545 implementation.

Some complex recurrence combinations, custom time-zone definitions, RDATE entries, RANGE overrides and unsupported daylight-saving patterns may be skipped or reported as unsupported.

The Android importer supports files up to 8 MB and 10,000 VEVENT records, subject to the implemented validation rules.

Calendar import is a local file-based operation, not continuous synchronization with Google Calendar, Microsoft Outlook, CalDAV or other online calendar services.

7. Calendar Insights

Calendar Insights provides statistical information about the displayed calendar period.

Available information includes:

- Total events.
- Scheduled events.
- Completed events.
- Cancelled events.
- All-day events.
- Recurring events.
- Enabled reminders.

Calendar Insights can be enabled or disabled under:

Settings → Pages → Calendar

An Android launcher Calendar Insights widget is also available, summarizing the current month.

8. World clocks

The Calendar page includes a local world-clock system.

Users can maintain clocks for different countries, cities and time zones.

Features

- Add multiple world clocks.
- Search available time zones.
- Assign custom clock labels.
- Display local time for each selected zone.
- Display local dates.
- Display time-zone abbreviations.
- Edit existing clocks.
- Rearrange clock order.
- Delete unwanted clocks.
- Retain clock configurations in backups.

World clocks use the operating system's installed time-zone information, including applicable daylight-saving adjustments and nonstandard time offsets.

No location access, external clock service or Internet connection is required.

Clock accuracy depends on the device's system time and installed time-zone database.

9. Notes

Organized includes a comprehensive local note-taking and information-management system.

Notes can be used for personal records, business information, study materials, instructions, reminders, meeting notes, lists, ideas and general documentation.

Note creation and editing

- Create unlimited notes subject to available device storage.
- Optional note titles.
- Multiline note content.
- Edit existing notes.
- Delete notes.
- Creation and modification information where available.
- Dedicated reading interface.
- Dedicated editing interface.
- Search notes.
- Custom note backgrounds.
- Multiple photo attachments.
- Freehand sketches.

On Android, tapping a note opens its reading interface rather than automatically entering editing mode.

The pencil control opens the note editor.

The desktop edition uses a two-pane layout adapted to larger displays.

Note appearance

- Use the application theme background.
- Select individual note background colors.
- Independent color-wheel customization.
- Display note previews.
- Retain custom colors in local storage and portable backups.

Independent note pinning

Organized supports two separate note-pinning systems:

1. Pin within Notes.
2. Pin to Home.

Pinning a note within Notes places it in the pinned-note group without necessarily displaying it on Home.

Pinning a note to Home makes it available from the Home dashboard without changing its independent Notes-page pin status.

Planned notes

Assign an optional planned date to a note.

- Set the note for today.
- Select another date.
- Change the planned date.
- Remove the planned date.
- Display applicable notes in the Home daily agenda.
- Include planned notes in Daily Insights.

A planned date is separate from the note's creation date.

Note expiration

Individual notes can have optional expiration dates.

- Enable expiration for a selected note.
- Assign an expiration date.
- Change the expiration date.
- Disable expiration.
- Automatically remove expired notes during applicable maintenance operations.

Notes without an expiration date remain stored until manually deleted.

Multiple-note selection

Organized supports bulk note management.

- Long-press selection on Android.
- Select multiple notes.
- Select all eligible notes.
- Bulk pinning and unpinning.
- Bulk deletion.
- Bulk export.
- Separate management of Home and Notes pins.

Protected notes are excluded from unauthorized bulk operations.

Photo attachments

Attach photographs to individual notes.

- Multiple photographs per note.
- Local image selection.
- Display photographs in the note reader.
- Retain photographs within note data.
- Include supported photographs in PDF exports.
- Preserve media in portable backups.

Android samples imported images to an approximate maximum 2,000-pixel edge for storage efficiency.

Freehand sketches

Create handwritten drawings and diagrams within notes.

- Freehand drawing.
- Select drawing ink color.
- Undo drawing actions.
- Clear the drawing area.
- Save sketches as note attachments.
- Retain sketches in backups.
- Include applicable drawings in PDF exports.

Clickable contact information

Recognized information within supported text views can be opened directly.

- Website URLs.
- Email addresses.
- Telephone numbers.

Links are handed to the appropriate installed operating-system application.

Organized does not need to provide its own web browser, email client or telephone service.

Note exports

Export individual notes or multiple selected notes.

Supported formats:

- TXT.
- PDF.

TXT exports preserve note text and applicable attachment information.

PDF exports can include note text, photographs and sketches.

TXT and ZIP note imports

Import existing text documents into Organized.

Supported import methods include:

- Single TXT file.
- Multiple TXT files.
- ZIP archive containing TXT files.
- Multiple supported files and archives.

Each individual text file becomes a separate note.

The filename is used as the initial note title, and its text becomes the note body.

Android text decoding supports UTF-8, UTF-16 with recognized byte-order markers and selectable legacy Windows-1251 or Windows-1252 decoding.

Exact title-and-content duplicates are skipped during supported imports.

Nested ZIP archives, encrypted ZIP archives and unsupported file types are not imported.

10. Shopping Lists

Organized provides a complete local shopping-list and purchase-planning system.

Shopping-list management

- Create multiple shopping lists.
- Assign individual list names.
- Add list notes.
- Select a currency label.
- Customize list colors.
- Pin lists to Home.
- Rearrange shopping lists.
- Duplicate shopping lists.
- Delete shopping lists.
- Reset purchased-item statuses where available.

Product information

Individual shopping-list items support:

- Product name.
- Quantity or volume.
- Measurement unit.
- Supplier or store.
- Optional price per unit.
- Additional notes.
- Purchased status.

Products can be edited, rearranged, duplicated and deleted through the available management controls.

Purchase tracking

Mark items as purchased using their checkboxes.

Purchased items move into the completed group at the bottom of the list.

Unchecking an item returns it to the unpurchased group.

This keeps outstanding purchases visible without requiring completed products to be deleted.

Shopping calculations

Organized calculates applicable shopping costs using entered quantities and unit prices.

- Individual product costs.
- Total priced-item cost.
- Purchased-item cost.
- Separation of priced and unpriced products.
- Decimal-based calculations.

Currency labels are configurable. Organized does not perform automatic foreign-exchange conversion.

Shopping-list exports

Shopping lists can be exported using supported document formats, including TXT and PDF where available.

Shopping information, product ordering, prices, quantities and purchased states are included in portable backups.

11. Scientific Calculator

Organized includes an integrated scientific calculator accessible from the Calculator page and the Android calculator header shortcut.

Mathematical operations

- Addition.
- Subtraction.
- Multiplication.
- Division.
- Parentheses.
- Decimal calculations.
- Percentage calculations.
- Powers.
- Roots.
- Trigonometric functions.
- Logarithmic functions.
- Mathematical constants.
- Degree and radian modes.

The calculator operates locally without an external computation service.

Additional calculators

The Calculator dropdown provides access to the following specialized utilities.

Unit Converter

Convert supported units across ten measurement categories.

Useful for everyday calculations, technical measurements, construction, cooking, travel and general conversions.

Percentage Calculator

Calculate common percentage relationships and percentage-based values.

Tip Calculator

Calculate gratuities and divide expenses between multiple people.

Number Base Converter

Convert numbers between supported numeral systems using bases from 2 through 36.

This includes binary, octal, decimal and hexadecimal conversions.

Date and Age Calculator

Perform supported date-difference and age calculations.

Aspect Ratio Calculator

Calculate proportional dimensions while maintaining a selected aspect ratio.

Useful for photographs, video, screens and design work.

Loan and EMI Calculator

Calculate fixed-rate monthly loan payments using standard amortization calculations.

Fees and other additional lender-specific charges are not automatically included.

Formulas

Access seven common mathematical formula calculations.

Unit Circle

Explore trigonometric relationships through the interactive unit-circle utility.

12. Tools and practical utilities

Organized incorporates ten practical utilities within its dedicated Tools page.

All supported measurements, calculations and signal processing are performed locally.

12.1 Sound Meter

Use a compatible microphone to measure relative audio signal levels.

- Live microphone input.
- Relative RMS audio measurement.
- Decibel full-scale readings.
- Local processing.
- No saved audio recordings.
- Start and stop controls.

The Sound Meter provides relative dBFS measurements rather than professionally calibrated sound-pressure-level readings.

Microphone availability and permission are required.

12.2 Metal Detector

Use a compatible Android magnetometer to measure magnetic-field strength.

- Magnetic-field readings.
- Microtesla measurements.
- Local sensor processing.
- Sensor availability detection.

The tool measures magnetic fields and may respond to nearby magnetic or ferromagnetic objects.

It is not a replacement for a professional metal detector.

Desktop computers without compatible magnetometer hardware display an availability notice.

12.3 Flashlight

Control the compatible Android camera flashlight.

- Turn the flashlight on.
- Turn the flashlight off.
- Detect unavailable flashlight hardware.
- Release flashlight resources when leaving the utility.

Camera permission and compatible hardware are required.

The desktop edition retains an availability page because general desktop operating systems do not provide a universal flashlight-control interface.

12.4 Stopwatch and Timer

Measure elapsed time using the integrated timing utility.

Android includes stopwatch and timer functionality with applicable start, stop and reset controls.

The desktop edition includes a stopwatch adapted to computer use.

These utilities operate in the foreground and are not intended to replace the dedicated Daily Schedule alarm system.

12.5 Color Picker

Organized includes manual color selection and platform-specific visual color sampling.

Manual Color Picker

Android supports:

- Interactive color wheel.
- Hue and saturation selection.
- Brightness adjustment.
- HEX color values.
- RGB color values.
- HSV color values.
- Copy selected HEX value.

Android live-camera Color Picker

The Android Color Picker opens a compatible rear-camera preview with a centered crosshair.

- Live camera preview.
- Centered sampling crosshair.
- Averaged center-region color sampling.
- Live HEX readings.
- Live RGB readings.
- Live HSV readings.
- Hold selected color.
- Resume live sampling.
- Copy selected HEX value.
- Restart camera.
- Switch to manual color selection.

Camera frames are processed locally and are not saved as photographs or video recordings.

The camera is released when the tool is closed, the application is backgrounded or manual mode is selected.

Results depend on lighting, camera hardware, exposure and white balance.

Ubuntu, Linux and Windows Color Picker

The desktop Color Picker uses an existing local photograph.

Supported image formats include:

- PNG.
- JPEG.
- WebP.
- BMP.
- GIF.
- TIFF.

The photograph is displayed within the desktop application.

Move the mouse over the photograph to sample the corresponding original image pixel.

- Crosshair mouse pointer.
- Live color preview.
- HEX color output.
- RGB color output.
- Left-click to lock the selected color.
- Unlock selection.
- Copy HEX value.

The original photograph is not modified.

12.6 Morse Code

Convert text into Morse code and supported Morse code back into text.

- Text-to-Morse conversion.
- Morse-to-text conversion.
- Local processing.
- No network connection required.

The utility provides textual conversion rather than a complete radio communications system.

12.7 Metronome

Generate rhythmic timing signals for music practice and other activities.

Android supports:

- Configurable beats per minute.
- Tempo range from 30 to 300 BPM.
- Configurable beats per bar.
- Between 1 and 16 beats per bar.
- Audible beat signals.
- Accented first beat.
- Beat-position display.
- Start and stop controls.

Desktop metronome playback uses the available local desktop audio or alert mechanisms.

12.8 Pitch Tuner

Analyze microphone input to estimate audio pitch.

Useful for musical instruments, voice practice and general frequency identification.

- Live microphone processing.
- Local pitch estimation.
- No saved audio recordings.
- Start and stop controls.

A compatible microphone and relevant permissions are required.

Desktop microphone utilities require the optional sounddevice library and compatible input hardware.

12.9 Tone Generator

The Android Tone Generator has been revised in version 1.1.7 to use a dedicated streaming audio implementation.

Supported frequencies range from 20 Hz to 16,000 Hz.

Available waveforms:

- Sine.
- Square.
- Triangle.
- Sawtooth.

The default frequency is 440 Hz.

Updated Android audio system

- Native Android AudioTrack streaming.
- 44,100 Hz sample rate.
- 16-bit PCM audio.
- Mono output.
- Continuous waveform generation.
- Phase-continuous sample generation.
- Dedicated background audio-generation thread.
- Audio buffer sizing based on device requirements.
- Play and stop controls.
- Playback resource cleanup.
- Automatic cleanup when leaving the utility.

The updated system generates actual waveform samples rather than depending on a short predefined system tone.

The Android implementation is designed to support continuous playback until stopped.

The desktop edition currently retains a system-alert-tone fallback. It does not yet implement the Android edition's selectable-frequency waveform synthesis.

12.10 Vibration Patterns

Test supported Android vibration hardware using six predefined patterns.

- Tap.
- Double tap.
- Heartbeat.
- Pulse.
- Wave.
- SOS.

Includes stop functionality and vibration cleanup when leaving the utility.

Compatible vibration hardware is required.

The desktop edition reports the absence of a standard controllable vibration motor rather than simulating unavailable hardware.

13. Focus and productivity management

Organized includes an optional Android Focus system designed to reduce distractions and support structured daily routines.

Focus is managed through:

Settings → Focus

The system is disabled by default until enabled by the user.

Focus profiles

Create multiple independent Focus profiles.

Each profile can include:

- Custom profile name.
- Enabled or disabled status.
- Selected weekdays.
- Start time.
- End time.
- All-day operation.
- Overnight intervals.
- Blocked applications.
- Quiet applications.
- Per-application screen-time limits.
- Optional Ubuntu Launcher integration.

Multiple active profiles can combine their applicable restrictions.

Application blocking

Select applications that should be restricted during an active Focus interval.

Android application blocking requires user-granted accessibility access.

Organized uses applicable foreground package information to identify blocked applications and return the user to Home.

It does not need to retrieve or record the contents displayed within other applications.

Essential protected applications, including Organized, the system settings, the default dialer and applicable launcher components, are excluded from blocking.

Screen-time limits

Configure individual daily application usage limits.

- Limits from 1 to 1,440 minutes.
- Independent limits for selected applications.
- Local usage-statistics processing.
- Enforcement during applicable Focus intervals.
- Daily usage calculated from local midnight.

Android usage-access permission is required.

Organized does not transmit application-usage information to an external service.

Quiet applications

Select applications whose eligible notifications should be temporarily deferred during active Focus intervals.

Android notification-listener permission is required.

The system uses notification snoozing rather than intercepting all notification delivery.

Calls, alarms, protected applications and certain ongoing notifications are exempt.

Notification text is not recorded or stored by Organized.

Task-linked Focus profiles

Focus profiles can be linked directly to Daily Schedule tasks.

Instead of manually entering fixed start and end times, users can select:

- A Daily Schedule profile.
- A starting task.
- An ending task.
- Applicable weekdays.

Focus activation follows the scheduled times of the selected tasks.

If task times are changed, the associated Focus boundaries are recalculated.

Task-linked Focus supports overnight intervals when the selected task occurrences form a valid interval.

The system retains task identifiers rather than relying only on task names.

Invalid or missing task references cause the associated rule to become inactive until corrected.

Ubuntu Launcher integration

Organized can integrate with the compatible Ubuntu Launcher Android application developed by Maclean Of Duart Enterprises.

This integration can activate the launcher's scheduled dumb-phone mode during an applicable Focus interval.

- Schedule-based launcher restrictions.
- Automatic activation.
- Automatic expiration.
- Retention of independent manual launcher settings.
- Use of the launcher's existing application allowlist.
- Local communication between compatible applications.

The applications must use compatible versions and matching signing certificates for the signature-protected integration.

Ubuntu Launcher integration does not require cloud communication.

Desktop Focus

The desktop edition retains local Focus rule configuration and portable Focus data.

Desktop operating systems do not expose Android's accessibility, usage-access or notification-listener systems.

Consequently, the desktop edition does not silently terminate other applications or claim to provide the same application-blocking enforcement as Android.

Focus is a voluntary productivity aid rather than a tamper-resistant parental-control or device-administration system.

14. Security and access control

Organized includes multiple independent security scopes.

Application lock

Protect access to the main application using a configured PIN or password.

Notes section lock

Protect access to the entire Notes section independently of the application lock.

Individual note locks

Protect selected notes using individual credentials.

Opening a protected note requires the appropriate authorization.

Automatic inactivity locking

Configure automatic locking after a selected period of inactivity.

Android supports:

- Optional automatic locking.
- Default five-minute inactivity interval when credentials are configured.
- Adjustable timeout from 1 to 1,440 minutes.
- Locking after applicable background inactivity.
- Manual Lock Now functionality.
- Credential verification after a cold application launch.

Credential security

Security credentials use:

- Salted password hashing.
- PBKDF2-HMAC-SHA256.
- 210,000 hashing iterations.
- Independent credential scopes.
- Failed-attempt handling.
- Local credential verification.

The application does not require an external authentication server.

Protected information handling

Protected note content is restricted in applicable areas, including:

- Home previews.
- Notes previews.
- Search results.
- Unauthorized bulk selection.
- Unauthorized exports.
- Launcher widgets.

Android uses secure-window protection when applicable locks are configured.

Important security distinction

Organized's PIN and password systems provide application-level access control.

They do not provide complete encryption of the underlying application database, exported documents or portable backup archives.

Users should protect their device storage and backup files using appropriate operating-system security and encryption.

Scheduled alarms may continue operating while the application is locked, and their configured task information may appear on the alarm screen.

15. Android launcher widgets

Organized supports native Android Home-screen widgets on compatible launchers.

Widget configuration is available under:

Settings → General → Widgets

Widget functionality

- Create section-based widgets.
- Select available widget sections.
- Configure widget content.
- Set maximum displayed rows from 1 to 20.
- Select applicable shopping lists.
- Reconfigure supported widget instances.
- Open Organized pages directly from widgets.

Widget sections can provide access to applicable information from:

- Home.
- Clock and date.
- Daily Schedule.
- Notes.
- Calendar.
- Shopping Lists.
- Daily Insights.
- Calendar Insights.
- Calculator.
- Tools.
- Settings.

Calculator, Tools and Settings widgets function as page-opening shortcuts rather than complete embedded interactive application interfaces.

Widget privacy

Protected note content is excluded from applicable widgets.

A configured application lock masks widget data as implemented by the Android widget system.

Widgets are refreshed following relevant local data changes and supported system events.

Android periodic widget updates may be delayed by operating-system scheduling.

Widget creation and placement require a compatible launcher.

Portable backups preserve logical widget configurations, but Android-controlled widget IDs and physical launcher placement must be recreated on the destination device.

The desktop edition provides in-app widget equivalents rather than native Android launcher widgets.

16. Settings and customization

Organized provides extensive configuration options for its appearance, navigation, pages, security and productivity systems.

General settings

- Application theme.
- Default startup page.
- Display configuration.
- Widget configuration.
- Local settings import and export.
- Portable backup and restoration.
- Android notification permissions.
- Exact-alarm permissions.
- Full-screen alarm permissions.

Display settings

Display settings are located under:

Settings → General → Display

Android includes ten independently editable application palette roles:

- Primary color.
- Secondary color.
- Highlight color.
- Warm accent color.
- Light background.
- Dark background.
- Light cards and panels.
- Dark cards and panels.
- Light header.
- Dark header.

Additional appearance controls include:

- Color-wheel selection.
- Palette reset.
- Custom Home photographs.
- Custom Home background colors.
- Text-size adjustment.
- Font-family selection.
- Bold text.
- Italic text.

Android text sizes can be configured between 12 and 30 sp.

Available font families include sans-serif, serif and monospace, with additional supported styling options.

Desktop appearance settings are adapted to the computer interface and its available fonts and color controls.

Application themes

- Light theme.
- Dark theme.
- Automatic or system theme.

Applicable application components use the selected theme and appearance configuration.

Pages settings

Individual application pages provide their own applicable configuration options.

Home settings

- Date visibility.
- Clock visibility.
- Seconds visibility.
- Time formatting.
- Date formatting.
- Home schedule visibility.
- Daily Insights visibility.
- Shortcut configuration.

Calendar settings

- Default calendar view.
- Time format.
- Starting weekday.
- Week-number visibility.
- All-day and multi-day grouping.
- Cancelled-event visibility.
- Event emoji display.
- Event-length settings.
- Calendar notifications.
- Calendar Insights visibility.

Notes settings

- Notes section security.
- Individual note protection.
- Applicable note-management preferences.

Security settings

- Application lock.
- Automatic locking.
- Inactivity timeout.
- Manual locking.
- Credential management.

Focus settings

- Global Focus enablement.
- Focus profiles.
- Application blocking.
- Quiet applications.
- Screen-time limits.
- Schedule-linked Focus.
- Ubuntu Launcher integration.
- Applicable Android permission management.

17. Multilingual support

Organized includes local language resources for six languages.

- English.
- Español — Spanish.
- Русский — Russian.
- Қазақша — Kazakh.
- Українська — Ukrainian.
- Deutsch — German.

Users can also select the system-default language.

Language settings are stored locally and retained in applicable backups.

The Android edition uses native Android localization resources.

The desktop edition carries the shared language resources and applies them to supported navigation and interface labels.

Some desktop-specific labels, uncommon messages, operating-system dialogs and legal license text may remain in English or the system language.

User-created notes, event descriptions and other personal information are not automatically translated.

No online translation service is required.

18. Universal cross-platform backup system

Version 1.1.7 introduces the Organized Portable Backup format shared between Android, Ubuntu, Debian, general Linux and Windows.

The backup system is designed to allow users to transfer their Organized information between supported platforms without depending on cloud synchronization.

Supported backup transfers

- Android to Android.
- Android to Ubuntu.
- Android to Linux.
- Android to Windows.
- Ubuntu to Android.
- Ubuntu to Windows.
- Windows to Android.
- Windows to Ubuntu.
- Transfers between supported desktop editions.

Backup contents

The portable backup includes the following applicable application information.

General information

- Application preferences.
- Language configuration.
- Default startup page.
- Theme settings.
- Display configuration.
- Palette colors.
- Font settings.
- Home configuration.
- Background photographs.
- Shortcut names and ordering.
- Page pinning.

Daily Schedule

- All schedule profiles.
- Main schedule designation.
- Viewed schedule designation.
- All scheduled tasks.
- Task descriptions.
- Repeat weekdays.
- Alarm enablement.
- Alarm lead times.
- Alarm durations.
- Applicable alarm sound settings.
- Vibration settings.

Notes

- Note titles.
- Note content.
- Creation and modification information.
- Planned dates.
- Expiration dates.
- Note background colors.
- Notes-page pins.
- Home pins.
- Photographs.
- Sketches.
- Applicable note security configuration.

Calendar

- Individual calendar events.
- Recurring event series.
- Expanded event occurrences.
- Event dates and times.
- Event descriptions.
- All-day events.
- Multi-day events.
- Event statuses.
- Event reminders.
- Recurrence exclusions.
- Individual occurrence overrides.
- Calendar pins.
- Calendar preferences.
- World clocks.
- Calendar Insights preferences.

Shopping Lists

- Shopping lists.
- List names and notes.
- Currency labels.
- Product names.
- Quantities.
- Units.
- Suppliers.
- Prices.
- Product notes.
- Purchased statuses.
- List and product ordering.
- Home pins.

Security

- Credential hashes.
- Credential salts.
- Security scopes.
- Application-lock configuration.
- Notes-lock configuration.
- Individual note-lock configuration.
- Automatic-locking preferences.
- Inactivity settings.

Focus and widgets

- Focus profiles.
- Selected application rules.
- Screen-time limits.
- Quiet-application configuration.
- Task-linked Focus references.
- Applicable launcher integration settings.
- Widget configuration templates.
- Widget section preferences.
- Applicable desktop-specific state.

Portable backup structure

The Organized Portable Backup uses a ZIP archive containing a standardized internal structure.

Required entries include:

- manifest.json
- data/portable-data.json
- calendar/all-events.ics

Applicable media is also included under the attachments directory.

Backup manifest

The manifest contains backup-format metadata and SHA-256 integrity information.

Authoritative portable data

The portable-data.json file contains the authoritative Organized data using the shared Android Store schema.

This preserves application-specific information that cannot be represented completely using ordinary calendar or text files.

Complete ICS calendar

Every portable backup contains:

calendar/all-events.ics

This file contains the expanded calendar occurrences represented by Organized, including imported and locally created events and supported recurring occurrences after applicable exclusions and overrides.

The original recurrence-series semantics and Organized-specific metadata remain preserved within the authoritative JSON data.

The included ICS file can also be used independently with compatible calendar applications.

Media preservation

Photographs, sketches and applicable background images are preserved in the portable data.

Media is represented in the JSON using Base64 data and duplicated under the attachments directory for inspection and interoperability.

Cross-platform conversion

The backup system handles applicable differences between Android and desktop representations.

This includes:

- Android signed ARGB color values.
- Desktop hexadecimal color values.
- Platform-specific appearance representations.
- Applicable alarm sound normalization.
- Portable widget configuration.
- Desktop-specific state.

Device-specific sound URIs, operating-system permissions, installed application identities and physical launcher widget placement cannot always be transferred directly.

Backup validation

The portable backup system performs validation before restoration.

Implemented validation includes:

- Backup format checks.
- Manifest validation.
- SHA-256 integrity verification.
- ZIP path safety checks.
- Individual entry size limits.
- Total archive size limits.
- Validation of major data structures.

Checksums provide integrity checking, not encryption or proof of the backup's origin.

Backup and restoration

Use the application's backup and restore controls to create or import portable archives.

A portable backup is a data-transfer and restoration system, not continuous synchronization between devices.

Restoration can replace existing local application data. Create a current backup before restoring another archive.

Legacy settings backups

Android retains its settings-specific JSON import and export functionality.

These smaller settings backups preserve applicable preferences and appearance information but are not equivalent to the complete portable backup.

For device migration or comprehensive application recovery, use the full portable ZIP backup.

19. Desktop application

Organized Desktop provides an interface specifically adapted for Ubuntu, Debian, Linux and Windows computers.

Desktop interface

- Persistent left-side navigation.
- Dedicated top action bar.
- Resizable application window.
- Wider content panels.
- Scrollable application pages.
- Organized card layouts.
- Two-pane Notes interface.
- Native desktop controls.
- Anchored dropdown menus.
- Mouse and keyboard interaction.
- Desktop-oriented calendar navigation.
- Improved use of larger screens.

The default desktop window size is 1,280 × 820 pixels, with a minimum size of 920 × 620 pixels.

The interface expands to accommodate larger monitors.

Desktop navigation

The persistent navigation provides access to:

- Home.
- Daily Schedule.
- Notes.
- Calendar.
- Shopping Lists.
- Calculator.
- Tools.
- Settings.

Desktop feature compatibility

The desktop editions retain the major platform-independent Organized systems.

These include:

- Home dashboard.
- Daily Schedule profiles.
- Task management.
- Desktop alarms.
- Notes and note security.
- Calendar and recurring events.
- ICS import and export.
- World clocks.
- Shopping Lists.
- Scientific Calculator.
- Additional calculators.
- Supported practical utilities.
- Desktop photo Color Picker.
- Appearance customization.
- Language configuration.
- Local data storage.
- Portable backup and restoration.

Android-specific hardware and operating-system functions are adapted where practical.

Features that require unavailable desktop hardware or Android-only APIs are identified rather than falsely represented as fully functional desktop equivalents.

20. Ubuntu and Debian installation

Organized is available in Debian-format application packages.

Standard package

Install the standard Ubuntu package from the directory containing the downloaded file:

sudo apt install ./organized-desktop_1.1.7-1_ubuntu_all.deb

The package installs the application and its desktop-menu entry.

Required system dependencies must be available.

Self-contained offline Ubuntu package

An AMD64 offline Ubuntu package is also available for compatible computers without an active Internet connection.

Installation:

cd ~/Downloads
sudo dpkg -i Organized-Desktop-1.1.7-Ubuntu-Offline-amd64.deb

The offline package is intended to provide the bundled runtime required for normal application operation on compatible Ubuntu systems.

Standard installation locations

Application files:

/usr/lib/organized-desktop

Application launcher:

/usr/bin/organized-desktop

The application can also be opened from the installed desktop application-menu entry.

21. Portable Linux edition

Organized is available as a portable Linux archive.

The portable edition includes the desktop application source, runtime requirements and a local startup script.

Extract the archive and enter its directory:

tar -xzf Organized-Desktop-1.1.7-Linux-Portable.tar.gz
cd Organized-Desktop-1.1.7-Linux-Portable

Run the supplied launcher:

chmod +x Run-Organized.sh
./Run-Organized.sh

The portable launcher can create a private Python environment and install the declared dependencies.

An Internet connection or locally available dependencies may be required during initial setup.

The portable archive is not the same as the self-contained offline Ubuntu package.

22. Windows edition

The Windows distribution includes:

- Organized.exe.
- Run-Organized.bat.
- Build-Windows.ps1.
- Desktop application source.
- Runtime requirements.
- License.
- Documentation.

Extract the entire Windows archive before launching the application.

Open Organized.exe or Run-Organized.bat from the extracted directory.

The supplied Organized.exe is a native x86-64 Windows launcher that starts the accompanying setup and application-launching process.

The launcher requires Python 3.10 or newer and may require Internet access during initial dependency installation.

After successful setup, the primary organizer functionality operates locally.

The supplied PowerShell build script can be used on Windows to produce a standalone executable using PyInstaller.

The included launcher should not be separated from its required accompanying files.

23. Local storage and data ownership

Organized stores application information locally.

Android

Application records and applicable attachments are stored in the application's private storage.

Android's document-selection system is used for supported file imports and exports.

Broad access to all device storage is not required for ordinary file-management operations.

Linux and Ubuntu

Application data is stored under:

$XDG_DATA_HOME/organized/organized-v1.json

When XDG_DATA_HOME is not configured, the default location is:

~/.local/share/organized/organized-v1.json

Windows

Application data is stored under:

%APPDATA%\Organized\organized-v1.json

Data persistence

Organized uses local JSON-based persistence and atomic file-saving mechanisms.

Desktop saving uses temporary-file writing and atomic replacement to reduce the risk of incomplete writes.

Regular portable backups remain recommended to protect against device failure, accidental deletion or storage corruption.

24. Privacy and independence

Organized is designed around local operation and user-controlled information.

The application does not require:

- A cloud account.
- A Google account.
- A Microsoft account.
- Google Play Services for its core functionality.
- Firebase.
- Advertising services.
- Analytics services.
- Tracking services.
- Remote telemetry.
- Mandatory online synchronization.
- An external calculation service.
- An external authentication server.
- An automatic update-checking service.

The Android manifest does not request Internet access.

The desktop application's primary functionality does not require a network connection after applicable dependencies have been installed.

Microphone, camera and sensor information is processed locally for the selected utility.

Organized does not save microphone recordings as part of its measurement tools or save live-camera Color Picker frames.

External links are opened using the user's selected operating-system applications. Those external applications operate according to their own permissions and privacy policies.

25. Android permissions

Certain optional features require Android permissions or special operating-system access.

These include applicable access for:

- Notifications.
- Exact alarms.
- Full-screen alarms.
- Device reboot events.
- Alarm foreground services.
- Display wake functionality.
- Vibration.
- Microphone.
- Camera.
- Accessibility services.
- Application usage statistics.
- Notification-listener services.

Permissions are associated with the relevant application functionality.

For example:

- Microphone access supports the Sound Meter and Pitch Tuner.
- Camera access supports the live Color Picker and Flashlight.
- Accessibility access supports optional Focus application blocking.
- Usage access supports optional screen-time limits.
- Notification-listener access supports optional notification quieting.

Users can leave optional functionality disabled if they do not wish to grant its required access.

26. Technical architecture

Android

- Kotlin.
- Native Android graphical components.
- Android AlarmManager.
- Android foreground media-playback services.
- Native Android notifications.
- Native Android AppWidget system.
- Camera2.
- TextureView.
- AudioTrack.
- Native microphone and sensor APIs.
- Android Storage Access Framework.
- Native localization resources.
- Local JSON persistence.
- PBKDF2-HMAC-SHA256 credential hashing.

Build configuration:

- Minimum SDK: 30.
- Target SDK: 36.
- Compile SDK: 36.
- Gradle: 8.13.
- Android Gradle Plugin: 8.9.1.
- Kotlin: 2.1.20.
- Recommended JDK: 17.

The Android application does not require runtime third-party libraries for its implemented core functionality.

Desktop

- Python 3.10 or newer recommended.
- Tk-based graphical interface.
- Shared portable data schema.
- Local JSON storage.
- Native file-selection dialogs.
- Operating-system link handling.
- Local alarm scheduler.
- Pillow-based image processing.
- PDF document-generation support.
- Optional sounddevice microphone processing.
- Platform-specific packaging and startup scripts.

The desktop application does not compile or embed the Android application runtime.

27. Building from source

Organized is distributed with source code for Android and desktop platforms.

Android build

Install a compatible JDK 17, Android SDK platform 36 and the required Android build tools.

Build a debug APK:

./gradlew :app:assembleDebug

Build a release APK:

./gradlew :app:assembleRelease --no-daemon

Release APKs must be signed using the appropriate signing key.

To update an existing installation without uninstalling it, use the same application signing identity as the installed version.

Private release-signing keys are not distributed as part of the public source code.

Linux desktop build and execution

Create a private Python environment:

python3 -m venv .venv

Activate it:

. .venv/bin/activate

Install the declared dependencies:

python -m pip install -r requirements.txt

Run Organized:

python -m organized

Windows desktop build and execution

Create a Python environment:

py -3 -m venv .venv

Install dependencies:

.\.venv\Scripts\python.exe -m pip install -r requirements.txt

Run Organized:

.\.venv\Scripts\python.exe -m organized

The supplied Build-Windows.ps1 script provides the Windows standalone-build procedure.

28. Testing and verification

The Organized source includes automated verification tools covering applicable application systems.

Android verification includes tests and source audits for:

- Core data handling.
- Daily Schedule profiles.
- Task timing.
- Alarm configuration.
- Calendar recurrence.
- ICS import and export.
- Recurrence exclusions.
- Calendar navigation.
- Notes.
- Note import.
- Note expiration.
- Shopping calculations.
- Home daily planning.
- Daily Insights placement.
- Focus rules.
- Security credentials.
- Calculator utilities.
- Camera color sampling.
- Dropdown behavior.
- Localization resources.
- Portable backup structure.

Desktop verification includes tests for:

- Local storage.
- Recurring events.
- Note expiration.
- Daily planning.
- Credential hashing.
- Calculator restrictions.
- Photo pixel selection.
- Note imports.
- Calendar exports.
- Clickable-link detection.
- Portable backup round trips.
- Cross-platform data conversion.
- Privacy-related source checks.

Run the desktop test suite using:

python -m unittest discover -s tests -v

Android verification scripts are available under the source archive's tools directory.

The Android and Ubuntu versions have successfully compiled and operated on the developer's devices.

Windows-specific runtime behavior, hardware-dependent utilities and every possible cross-platform migration combination should be tested on their respective target systems before being treated as fully verified.

29. Version 1.1.7 release highlights

Version 1.1.7 consolidates the existing Organized functionality and introduces significant improvements to cross-platform compatibility, desktop usability and Android audio generation.

Major changes include:

- Universal portable ZIP backup format.
- Android, Ubuntu, Linux and Windows backup interoperability.
- Complete expanded ICS calendar included in portable backups.
- Preservation of recurrence-series information.
- Preservation of notes, photographs and drawings.
- Preservation of schedules and alarm configurations.
- Preservation of shopping lists and purchased-item states.
- Preservation of security hashes and security settings.
- Preservation of Focus configuration.
- Preservation of logical widget configurations.
- Cross-platform color conversion.
- Backup integrity validation.
- Redesigned desktop interface.
- Expanded desktop schedule management.
- Expanded desktop note-management controls.
- Expanded desktop calendar-management controls.
- Expanded desktop world-clock management.
- Expanded desktop shopping-list controls.
- Improved desktop alarm controls.
- Daily Insights positioned beneath pinned Home information.
- Updated Android Tone Generator.
- Continuous native AudioTrack waveform synthesis.
- Improved Android audio playback and resource-cleanup architecture.
- Continued local-first operation.
- Continued AGPLv3 licensing.
- No mandatory cloud services, advertisements or tracking systems.

30. License

Organized is free and open-source software licensed under the GNU Affero General Public License version 3 only.

SPDX-License-Identifier: AGPL-3.0-only

Users may use, study, modify and redistribute Organized in accordance with the terms of its license.

Modified versions and redistributed software must comply with the applicable source-code availability and licensing obligations of the GNU Affero General Public License.

The complete license is included within the source distributions.

31. Developer

Maclean Of Duart Enterprises

Website:

https://macleanofduartenterprises.com

Source code and project repository:

https://github.com/Maclean-Of-Duart-Enterprises/Organized

Organized

One application for personal organization, daily routines, scheduling, notes, calendars, shopping, calculations, practical tools and focused productivity.

Local operation. Customizable functionality. Cross-platform portability. Open-source development. User-controlled information.

Copyright © Maclean Of Duart Enterprises.

Licensed under GNU AGPLv3.

<img width="1080" height="2400" alt="1000054295" src="https://github.com/user-attachments/assets/19a46243-3f4d-4ea5-9554-b1a1f4bafd51" />
<img width="1080" height="2400" alt="1000054294" src="https://github.com/user-attachments/assets/762b04ef-2dfb-4591-be2f-a6cf5e5be0c4" />
<img width="1080" height="2400" alt="1000054293" src="https://github.com/user-attachments/assets/08884e66-c332-439a-9949-b4f728553c08" />
<img width="1080" height="2400" alt="1000054292" src="https://github.com/user-attachments/assets/e87e61a4-f662-4ec6-8872-5b08c86bace1" />
<img width="1080" height="2400" alt="1000054291" src="https://github.com/user-attachments/assets/f49994ae-8833-4d60-9975-32e083cd3bde" />
<img width="1080" height="2400" alt="1000054290" src="https://github.com/user-attachments/assets/ecf987dc-ccb2-4187-b8af-0c3715e26595" />
<img width="1080" height="2400" alt="1000054289" src="https://github.com/user-attachments/assets/a4d3239d-fd9f-4772-8593-eb6346222af9" />
<img width="1080" height="2400" alt="1000054288" src="https://github.com/user-attachments/assets/10d5852c-ac53-4dc8-83fb-a355fa1475fa" />
<img width="1080" height="2400" alt="1000054287" src="https://github.com/user-attachments/assets/6ce99169-0198-48fa-814b-bcd566eacde9" />
<img width="1080" height="2400" alt="1000054286" src="https://github.com/user-attachments/assets/22a399fb-8279-441b-9ff4-005fc891f700" />
<img width="1080" height="2400" alt="1000054285" src="https://github.com/user-attachments/assets/3819743b-ab7f-49be-bbf4-61357539a664" />
<img width="1080" height="2400" alt="1000054284" src="https://github.com/user-attachments/assets/156507fc-c14f-46a7-b9e7-7f5e280beaff" />
<img width="1080" height="2400" alt="1000054283" src="https://github.com/user-attachments/assets/9e0a3b2e-8acd-4870-bfdd-24365e794760" />
<img width="1080" height="2400" alt="1000054282" src="https://github.com/user-attachments/assets/b0f952af-a39d-4646-b813-22ee3a4f32a1" />
<img width="1366" height="768" alt="1000054265" src="https://github.com/user-attachments/assets/173ef0c3-03f7-445e-90f4-28c6c1c4d9fa" />
<img width="1366" height="768" alt="1000054266" src="https://github.com/user-attachments/assets/9448c701-6e4e-4896-b5e9-0660426a151b" />
<img width="1366" height="768" alt="1000054267" src="https://github.com/user-attachments/assets/a1f8ea48-b423-47d9-aad7-39cb27265820" />
<img width="1366" height="768" alt="1000054268" src="https://github.com/user-attachments/assets/e2a7be94-45e7-4694-a087-bbdd0cffe3a7" />
<img width="1366" height="768" alt="1000054269" src="https://github.com/user-attachments/assets/37a9c391-5b6d-4b3f-a4b4-63ecca1b348d" />
<img width="1366" height="768" alt="1000054270" src="https://github.com/user-attachments/assets/cbc7b12e-9e9e-4022-bbc3-44ae6a943e73" />
<img width="1366" height="768" alt="1000054271" src="https://github.com/user-attachments/assets/9971dbed-12d1-484f-99af-28c521168dc2" />
<img width="1366" height="768" alt="1000054272" src="https://github.com/user-attachments/assets/207fc96a-bcc1-4db9-86c5-4e79c4126cde" />
<img width="1366" height="768" alt="1000054273" src="https://github.com/user-attachments/assets/ac2e799a-24a1-48b0-9285-9721139c215a" />
<img width="1366" height="768" alt="1000054274" src="https://github.com/user-attachments/assets/91d01628-45b4-47c5-ba46-208cfe2a5892" />
<img width="1366" height="768" alt="1000054275" src="https://github.com/user-attachments/assets/2e5eb4d7-7b1d-4afc-b798-1588c5ca8ee6" />
