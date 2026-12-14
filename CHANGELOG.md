Changelog
-------------
1.3.20.256 (14-Dec-2026)
Fixes:
 - Flags: Nauru shown under its new IOC code NRO (was NRU)

1.3.20.253 (13-Dec-2026)
Fixes:
 - Flags: a team code without a flag file shows the UWW flag (scoreboard, HTML page, MMA winner block, end-of-match window) instead of an empty or broken image; an empty code no longer keeps the previous bout's flag
 - Flags: Northern Mariana Islands (MNP) added

1.3.20.250 (28-Nov-2026)
New:
 - UDP request "status": a receiver (LGTV) can ask at any time where the match stands; the answer goes back to the sender (protocol 2k26.3)
 - MMA judge tablets: each card is checked against the memory sheet; a card without a winner (TIE) is decided by the mat chairman
 - Pankration extra round (Pankration Rules art. 5.1): announced to the judge tablets, OVERTIME column on the judge sheet, EXTRA column on the public table; the judge's total is the extra-round card, which decides the winner
 - Pankration extra round: its card can also be entered by hand in the judge's scorecard window
 - Weight category name taken from Arena (+84 kg instead of 93); the weight keeps its plus sign (+77)
 - Arena match list: the Sport column shows the whole category name
Operator:
 - Judges are labelled J1, J2, J3
 - Judges' country read from Arena
 - MMA judge sheet: a judge's block opens the scorecard window only for a click pressed and released on it
 - MMA and Pankration: no INVERT ADVANTAGE when the judges' totals are tied
Fixes:
 - Auto-update: the update window no longer closes on its own before "Update" can be clicked
 - Installer: always replaces the previous version
 - Official version: no "BETA VERSION" in the window title

1.3.20.231 (26-Nov-2026)
 - Challenge: a challenge accepted by mistake can be cancelled with the new CANCEL button, also from the mat chairman tablet; the athlete keeps the challenge

1.3.20.222 (26-Nov-2026)
 - The injury time and the match clock never run together: starting one is refused while the other runs

1.3.20.216 (26-Nov-2026)
New:
 - MMA and Pankration: new public scoreboard and operator screen (judges' cards for each round, deductions, breaks between rounds, winner band, list of officials)
 - MMA and Pankration: the number of rounds and the extra round follow the sport configuration in Arena
 - Judge and mat chairman tablets (UWW Judge Tablet): pairing, list of bouts, points and cautions, challenge, score sheets sent to Arena through the scoreboard
 - Grappling: extra round before overtime (Grappling Rules, July 2026)
 - HTML scoreboard: MMA and belt wrestling layouts
 - Flags 2026; a club code of any length is shown with its flag
 - Real-time UDP protocol 2k26.1: new documentation, winner message repeated, MMA judges' cards message
Rules:
 - Wrestling tie criteria follow Art. 29
 - Greco-Roman: a passivity gives a point only for the 1st and the 2nd of the match
 - Verbal warning and activity time by age group (U11, U13, U15, U17 and Veterans start with the activity time)
 - Beach wrestling: 2VIN uses the score before the ranking criteria; a 0-0 falls back to the draw number
 - Kazakh Kuresi: counters and tie criteria
 - A bout can be closed without a winner for 2VIN and 2VFO
Operator:
 - Arena not answering never blocks the scoreboard: results are kept and sent later
 - Challenge: the result is sent to Arena when it is decided; a lost challenge entered by mistake can be taken back
 - Challenge: the banner moves up when an activity or injury time is shown, and the timers stay on screen
 - Main clock, activity and injury time: each one has its own + and - buttons; + adds one second to the displayed time
 - Injury time typed by the operator is the displayed time; hiding the activity time no longer resets it
 - A bout typed in by the operator is no longer sent to Arena
 - Settings: Arena auto discovery works again
Fixes:
 - The activity and injury timers come back on the public scoreboard after a challenge
 - UDP referees message: the team is sent without a closing bracket

1.3.19.3 (27-May-2026)
 - Fix: AutoUpdate always shows there is a new version 

1.3.19.2 (21-May-2026)
 - Fix: visibility Alt Activity U17, U15, Veterans

1.3.18 (11-May-2026)
 - HotFix: Verbal Warning for U15/U17/Veterans

1.3.12 (28-Apr-2026)
 - Fix: Verbal warning on U17 (Blue side)

1.3.9 (24-Mar-2026)
 - Revert to legacy TV Screen (Scoreboard)
 - Fix: tie criteria do not handle “last technical point(s) scored” properly

1.3.4 (2-Mar-2026)
- Fix UWW Background image
- Fix challenge bumper press

1.3 (30-Jan-2026)
This version and above requires “.NET Desktop Runtime 8.0.23”. If you need to download, get it from https://dotnet.microsoft.com/download/dotnet/8.0
- Fix time background color change when start or stop timer
- Audio bip on last 10 seconds of each round
- Fix issue with 0 caution sport start button
- Fix Passivity/Activity by sport (Only GR/FS or WW)
- Fix changing sport config on the fly
- Fully HTML scoreboard for WRE and BW with machine timecode synchronisation for very less delay between screens (Smart TV connected via wire)
- Preload match after ESD
- UDP Demo ("dmo") message for demo mode (0/1)
- Add load matches button on tablet mode in UI
- Add red line over the match number when no connection
- Cache all images used and audio
- When FillUI we select HTML if (Olympic BW GP) or show legacy if MMA & KK (get previous TV screen position and size)
- Non Technique Points (GR 1-1 Rule) cautions or challenge lost or passivity, highlight only opposite side
- Remove leg foul

1.2.40.13 (10-Sep-2025)
 - Update: Use normal advantage on Greco Roman style 1:1 result if both athletes have 1 caution

1.2.40.10 (23-Jun-2025)
 - New: Ability to use opposite advantage in Greco Roman style when match ends 1:1 (Enable it in Custom Settings dialog)

1.2.40.2 (27-May-2025)
 - Update AIN and SYR Flags
 - New: keyboard shortcuts for new challenge buttons (CTRL+R, CTRL+B)
 - Activity Time for Grappling
 - New 2025 Beach Wrestling Rule for 2VIN in Semi-Final or Medal matches

1.2.39.42 (09-Feb-2024)
 - Allow to change points during challenge
 - Shows Verbal Warning & Passivity in score timeline
 - Fix Beach Wrestling tie criteria

1.2.39.27 (13-Oct-2023)
 - Fixes to Kazakh mode
 - Fix Start/Stop button is disabled in Desktop mode

1.2.39.22 (11-Aug-2023)
 - New: Add flag for AIN
 - Update: Disable time start/stop button at reaching the Max number of cautions 
 - Update: Change the color of the timer at round ends  

1.2.39.9 (30-May-2023)
 - Fix: Some user is experiencing crash at startup. These errors are being logged now and application can be launched.
 - Update: Add the Event ID and Event name to the "mch" UDP message

1.2.39.4 (05-Apr-2023)
 - New: Submit challenge information to Arena (requires Arena 1.5.86 or later)
 - Update: Beach Wrestling – underline winner in case of a tie 0:0
 - Update: Add transparent white frame around flags on Waiting Screen
 - Update: Updated UI design
 - Update: Validate ArenaURL format on Setup screen
 - Fix: Missing Advantage button in Tablet mode
 - Fix: Referee numbers are not always shown on Waiting Screen
 - Fix: some minor fixes

1.2.38.16 (14-Mar-2023)
 - New: Logfile to store application logs for troubleshooting (%LOCALAPPDATA%\UnitedWorldWrestling\Log)
 - Update: Improve flags readability on the Waiting screen
 - Fix: Application may crash at launch time
 - Fix: Showing matches from weight categories marked as invisible to public in Arena

1.2.38.4 (13-Feb-2023):
Arena 1.5.85 or later requires this version as minimal. Earlier versions of UWWtiming CANNOT work with the new versions of Arena!
 - Compatible with the new authentication method of Arena 1.5.85+
 - New: Autodiscover Arena credentials (Setup window)

1.2.37.16 (07-Dec-2022):
 - New: Ability to select a specific event at Load Matches (Available Fights) screen and process matches only from that event.
 - New: Ability to cancel challenge popup. Available options are Won/Lost and cancel.
 - Fix: “Arena is not available” popup is shown multiple times if Arena is not available. From now, it’s shown only once 

1.2.37.5 (28-Oct-2022):
 - Fix: In some cases Arena Start List shows the same match info about the running match above multiple mats

1.2.37.2 (14-Oct-2022):
 - Support up to 26 mats
 - UDP message “mch” is expanded with weight category id

1.2.36.8 (02-Aug-2022):
- Fix: High CPU utilization detected during application usage
- Fix: Adjusting Activity timer does not work properly in countdown mode

1.2.36 (27-Jun-2022):
 - Improved network outage management
 - Support up to 10 mats

1.2.35 (27-Mar-2022):
 - Setup panel has new option: Scoreboard margin. This allows to set a border around the TV screen scoreboard where the TV does not support fit to screen in full screen mode
 - Fix: Cautions don't get updated when matches flips between styles

1.2.34.5 (15-Feb-2022):
 - Tablet mode shows scores technical points in both rounds
 - Intorucing Leg Fouls
 - Further UI imrpvements for Tablet mode

1.2.33.35 (7-Nov-2021):
 - Further UI improvements for tablet mode (aka Alternate UI)
 - Fix: Next match screen does not load automatically

1.2.33.13 (29-Oct-2021):
 - UI fixes for tablet mode
 - Network timeout adjustment

1.2.33.0 (27-Oct-2021):
 - Sending cautions along with technical points to Arena

1.2.32.23 (4-Oct-2021):
 - Update on Bahrain flag (BRN)
 - Logfiles are stored under %LOCALAPPDATA%\UWWTiming folder

1.2.32.18 (28-Sep-2021):
 - Fix Russian flag (RWF)

1.2.32.15 (27-Sep-2021):
 - New flag: ROC is added
 - Update: flag rendering module is ugpraded

1.2.32.12 (21-Sep-2021):
 - New: Beach Wrestling - show weight of the wrestlers (if recorded in Arena) on End Of Match screen
 - Fix: UI fixes for Beach Wrestling fights
 - Fix: AutoUpdate closes the application automatically
 - Some updates on Mercure server communication

1.2.32.1 (1-Sep-2021):
- New: new matches are refreshed in the background
- New: Custom timer settings are retained
- Improvements on Network packets
- Fix: Rest time is not recalculated for new matches
- Fix: UI fixes

1.2.31.1 (11-Feb-2021):
 - Support for Kazakh Kuresi scoreboard type
 - Some UI fixes in tablet mode

1.2.30.16 (01-Feb-2021):
 - Fix: Can't send match results to Arena in some cases

1.2.30.13 (26-Jan-2021):
 - New: Auto Updater module
 - Fix: Unable to load matches from Arena 1.5.70, Time is displayed in invalid format, Period does not end

1.2.30 (8-Dec-2020):
 - New: Verbal Warning button
 - New: Overtime support (requires Arena support)
 - New: Dynamic number of cautions (requires Arena support)
 - New: Autoupdate
 - Fix: Preserve settings across upgrades
 
1.2.29.22 (20-Apr-2020):
 - Using new installer

1.2.29.17 (20-Apr-2020):
 - Redesigned End of Match buttons (generated according to the weight category Victory types)
 - Beach Wrestling has "Bleeding" time instead of "Injury"
 - Exposing match details via SocketIO protocol 
