# CPD Range Target Control

<img width="1983" height="793" alt="image" src="https://github.com/user-attachments/assets/66b43d6c-0ca7-4143-83f6-1cb8a4265fc6" />

Members: Vidhula Oviya Vasanthan, Luke Sapp, Joey Borrelli, Isaac Brown, Connor Smith

Project Description:
A web-based control and qualification-tracking system for the Cookeville Police Department's range.

## Control Targets

- Raise or hide individual targets, or control groups using **All**, **Odd**, **Even**, and **Random**.
- Turn on **Manual Mode** before using the target controls. The manual target buttons stay hidden until it is on.
- Choose which targets to use when starting a drill: all, odd, even, or individual targets. The last drill's targets are pre-selected, and the drill starts only after you confirm.
- Filter the target display by number or range in the collapsible **View** section, hide unavailable targets, and switch between grid and list views.
- Mark a target unavailable in **Settings**. It is shown as defective and excluded from drills and manual commands.

<img width="1280" height="1100" alt="range-control" src="https://github.com/user-attachments/assets/a4fa6274-4559-4337-9086-0b7a94d3fe26" />

## Run and Manage Drills

- Browse drills and filter them by qualification. The drill list on **Range Control** is grouped by qualification.
- Add and delete custom qualifications with **Manage qualifications**. Pistol, Rifle, and SWAT are built in.
- Create and edit drills with a sequence builder. Add **Present**, **Hide**, **Delay**, **Yield**, and **Run Drill** steps. A Yield waits for you to press Start before the drill continues.
- Configure steps for all selected targets, specific targets, or a random number of targets.
- Give a drill a description. It is shown on **Range Control** as the briefing, along with the stage about to run. The built-in Pistol, Rifle, and SWAT drills include the text of the department qualification sheets.
- Combine saved drills into larger drills. Rename drills and remove drills that are no longer in use.
- Start, pause, and resume a drill with one large **Start / Resume / Pause** button. **Stop** and **Reset** stay pinned to the bottom of the screen.
- Go back, redo, or skip a stage, tap a part of the current stage, or jump to any stage or part, without restarting the drill. This works while the drill is running or paused.
- See the current drill, stage, part, target positions, and remaining delay time. While a drill runs, the status bar stays pinned to the top and says what happens next.
- The selected drill and its targets are kept when you switch pages.
- Set an instant, fixed, or random countdown before a drill starts or resumes. Cancel the countdown before it sends a command.

<img width="1280" height="1000" alt="drill-builder" src="https://github.com/user-attachments/assets/112efa09-43c4-4358-95c7-f2225f30e1fa" />


## Record Qualification Results

- The CPD officer roster is preloaded. Add officers, and edit their names and badge numbers in **Settings**.
- Enter one or several dated scores for an officer.
- Search results by officer name or badge number; filter by qualification, score, and date; and sort by score or date.
- Review officer averages, top scores, and attempt counts for the last 12 months.
- Export selected qualification results as a PDF.

<img width="1280" height="1000" alt="qualification-results" src="https://github.com/user-attachments/assets/71794e0b-5ef3-4f73-8123-620151fefed3" />


## Settings and Connection

- Change the **CPD Range Control** Wi-Fi password. Phones must reconnect after a password change.
- Set a drill-start countdown separately on each phone. **Range Control** shows the current setting with a link to change it.
- Adjust the target flip delay (how long a target takes to turn and face the shooter before drill timers start; default 0.3 s).
- Choose the **Normal** or **Tactical** theme on each phone.
- Drills, target availability, officers, qualifications, and scores are saved on the controller and shared across connected phones.
- The web interface and supporting assets are stored on the controller for use without an internet connection.
- View controller connection quality and hardware availability.

<img width="1280" height="1100" alt="settings-connection" src="https://github.com/user-attachments/assets/5900b419-8ee6-43ee-9f5b-6052f14feb82" />

## Hardware

An ESP32-S3 drives two MCP23S17 SPI I/O expanders, which switch three SainSmart 8-channel relay boards. Each relay powers one target's MAC 12 V pneumatic valve through a 3 A fuse and a diode/MOV surge clamp, over the range's original buried field cable. A powered valve turns its target to face the shooter; losing power hides every target.

- **Power:** Tripp Lite PR-40 (13.8 V) through a 7 A slow-blow fuse feeds the relay contacts and valves. A Pololu 5 V converter, fused at 3 A, powers the relay boards and the ESP32. The expanders run from the ESP32's 3.3 V pin.
- **Expander to relay map** (from [`include/pins.h`](include/pins.h), which is authoritative): MCP23S17 #1 GPB7–GPB0 → relay board #2 → targets 1–8; MCP23S17 #1 GPA7–GPA0 → relay board #1 → targets 9–16; MCP23S17 #2 GPA7–GPA4 → relay board #3 IN1–IN4 → targets 17–20. The diagram labels relay boards #1 and #2 the other way round.
- **SPI:** SCK GPIO 12, SI (MOSI) GPIO 11, SO (MISO) GPIO 13, CS GPIO 14 (expander #1) and GPIO 10 (expander #2), with 10 kΩ pull-ups on both CS lines.

Full wiring diagram ([PDF](docs/architecture/CPD_Range_Diagram_Final.pdf)):

![CPD range wiring diagram](docs/architecture/CPD_Range_Diagram_Final.png)
