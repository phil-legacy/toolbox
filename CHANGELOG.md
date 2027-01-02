# What's new

**6 November 2026 · all tools:** the same credits in every About bubble: idea and specification Philippe RAYMOND, code Claude (Anthropic), PDF export jsPDF 2.5.1 (MIT licence). Same version numbers.

## STI2D 2I2D · Révisions

### v1.0.0 beta (December 2026)
- First public version: a free revision book in French for terminale STI2D (2I2D), in one HTML page with no external resource.
- 21 sheets covering the 2019 programme, in an order that depends on the option (AC, ITEC, EE, SIN); each sheet has a situation, interactive figures, worked examples, a summary, corrected questions and a guided problem.
- 50 original 3D views (joints, assemblies, bearings, foundations, the robot used as a common thread), a glossary that opens from the text, and a quick path for each sheet.
- A short mock exam with an indicative mark. The student can save it, as a file or as a code to copy, and resume it later, even on another device. Nothing is sent, nothing is stored by the page.
- Audited many times before publication. Original exercises, not extracts from exam papers; marks are indicative; the robot, the catalogues and some measurements are fictitious.

## SIN Lab · ESP32

### v1.4.0 beta (January 2027)
- First public version: a virtual ESP32 bench in French for the SIN option (terminale STI2D), in one HTML page with no external resource.
- Wiring with a control sheet and a power sheet, a pin guide that shows the possible pins for a component, and warnings on risky wiring.
- A MicroPython simulator that can be paused and run step by step: loops, lists, functions (`def`), PWM, analogue inputs; interrupts are not simulated. Errors are explained in French.
- 21 activities, from the first LED to functions, each with an automatic check, hints and a solution.
- The Python results were compared with the real MicroPython engine on about 500 generated programs. The page has not yet been compared with a real ESP32 board, nor used in class.
- Credits: idea, specification and teaching direction Philippe RAYMOND; code ChatGPT (OpenAI), then Claude (Anthropic).

## DCN Universel

**Withdrawn from the site on 2 January 2027**, for more tests before it is offered again.

### v1.5.0 beta 3 (January 2027)
- The 3D rendering choices are now « Simple » and « HQ » (high quality, with WebGL), one choice for both machines, kept in the browser.
- « Tool zoom » frames the tool tip, or the stock without a tool, with a scale in millimetres; on the lathe, a « Part » button next to « Machine ». « Expand » opens the 3D view full screen where the browser allows it.
- HQ: the milled stock is drawn on a finer grid when the view is still; helical cutter teeth and the collet; a procedural surface finish; a rim light; numbered turret stations and insert screws; a smoother turned part; reduced resolution only during sustained motion.
- Lathe, HQ: the bed frame of v1.4.1 (slideways, carriage, cross slide) and the « Realistic, no frame » choice are removed.
- The captions of the 3D view sit on a light background; the coolant jet is animated.

### v1.4.2 beta (January 2027)
- « Realistic » rendering of the 3D views, with the three.js 3D library (MIT licence, included in the page, still offline): metal, reflections and shadows, on both machines. « Rendering » menu in the top right corner of the view, one choice for both machines, kept in the browser; « Normal » stays the default; greyed out without WebGL. The PDF report and the section stay in normal rendering.
- Lathe, realistic rendering: chuck, headstock, turret disc and tailstock modelled in more detail (drawn, not simulated); the bed shown open, with two slideways for the tailstock and two for the carriage, which carries the cross slide and the turret. No handwheel on the tailstock: on a CNC lathe, the quill is moved by the program (M21 / M22 here). « Realistic, no frame » shows the turret alone.
- Milling centre, realistic rendering: T-slot table, vice and spindle head modelled in more detail; only the tool and the head move.
- The milled stock is drawn more faithfully in both renderings: thin ribs and slots kept (one drawing square wide), vertical walls, round holes with walls at 0° and 45°, through holes open, darker hollows. Step 2 gives the size of the drawing squares next to the cells of the computation; the « Section » view shows the fine details.
- 3D views: zoom from ×0.15 to ×24; a « Machine » button frames the whole machine and keeps the frame during the cycle; the M and W marks have a light outline.
- G83: at most 1,000 pecks; a smaller Q is refused at once (E131) instead of stopping short of the depth. New warnings: W320 (drilling cycle without depth, Z = R) and W323 (word with no effect in this cycle: Q outside G83, P outside G82).
- The Expert CN bubble of the first visit no longer covers the buttons of the 3D view.

### v1.3.0 beta (December 2026)
- The log folds to its title bar on both machines (▾ / ▸ button); where the page does not scroll, the 3D view takes the height freed. The choice is kept in the browser.

### v1.2.0 beta (December 2026)
- Lathe: the turret no longer looks like a tailstock (the hub and the housing drawn behind the disc are removed); axial tools (centre drill, drill, boring bar) are held in a collet chuck fixed on the face of the disc.
- 3D views: the mouse wheel zooms towards the point under the pointer, from ×0.3 to ×12 on both machines.
- Wide screens: a handle between the step and the view sets the split (drag, or left and right arrows; double-click returns to the original split); the same width for both machines, kept in the browser.

### v1.1.0 beta (December 2026)
- More credible 3D views on both machines: the part takes the colour of the chosen material, the skin of the stock stays dull and the machined surfaces are brighter; smoother shading and a light background.
- Lathe: headstock, an 8-station turret carrying every tool, turret indexing animated the short way, and a tailstock with real proportions (point, Morse taper, quill, body), drawn as it is checked.
- Milling centre: spindle head, vice with its screw and handle, T-slots, and a tool magazine with the tools in their pockets.
- These machine parts are drawn to place the machine; they are not simulated (stated in the help and in Expert CN).
- With the tailstock ticked, the stock comes faced and centre-drilled; the help recalls how a centre hole is made.

### v1.0.1 beta (December 2026)
- Step 4 (work origin G54), on both machines: the choice buttons now show the choice ("Stock face", "Face − 1 mm", "Other value" on the lathe; "Stock corner, top", "Other position" on the mill), one status line ("G54 not set", "✓ Active G54", or "Not applied yet"), no warning before anything is done, a diagram that places W on the part, and "Cancel this choice".
- "New" puts the machine back to power off.
- "Copy into" on the presetting bench no longer replays the measurement.

### v1.0.0 beta (December 2026)
- First public version: a teaching CNC simulator with a 3-axis milling centre (MCV-300) and a 2-axis lathe with a rear turret (TCN-250), in one offline page, in French and English.
- The same eight steps on both machines: operator panel (main switch, emergency stop, reset, hydraulics) and homing; stock and material, in the vice or the chuck; tools preset on an animated presetter; work offset G54; ISO program written with an insertion help; preview; cycle; report.
- Material removal on both machines, 3D views with the machine and work origins, target part from an STL file, handwheels for jogging, drilling cycles G81 to G83 on the mill.
- Alarms and warnings that say what to do; starting cutting data, each with its source.
- Expert CN: 131 help sheets, diagrams, a guide, a step-by-step demo, three guided exercises and six exercises that record measurements without automatic marking.
- PDF report (3D view of the part, tools, program) and export of the program as a commented .nc file.
- Audited many times before publication. A teaching simulation: it never validates a program for a real machine.

## Grafcet to ST

### v1.0.2 (December 2026)
- The "Forcing" example is redrawn: GDEF has no initial step any more; SECU activates it with GDEF{D1}, and its transitions (1) and (3) are sink transitions (shown as two warnings, on purpose).

### v1.0.1 (December 2026)
- Edges on the first scan now behave in the simulation as on a PLC (R_TRIG / F_TRIG blocks, IEC 61131-3): a signal already at 1 when the simulation starts gives ↑ on the first scan, and a signal already at 0 gives ↓. Before, the simulation missed that first ↓, while the generated ST code (unchanged) gives it. A new "Edges" entry in the help explains it.

### v1.0 (October 2026)
- First version: draw several grafcets (IEC 60848) in one project, with steps, transitions, AND / OR divergences and convergences, and links you can move.
- Receptivities in class notation: `.` AND, `+` OR, `/` NOT (drawn as an overline), `↑` `↓` edges, `[C>3]` comparisons, `3s/X12` timers (and `t1/X/t2`); `1` is drawn underlined.
- Actions: continuous, conditional, stored on activation / deactivation / event, each with an optional comment.
- Forcing orders G{steps}, G{*}, G{ }, G{INIT}, in a double frame, with the forcing hierarchy shown as levels.
- Macro-steps: each expansion opens in its own window, with an entry step E and an exit step S; in simulation the macro-step symbol lights its top, middle or bottom band.
- Checks while you draw: errors and warnings, including parallel branches that are not synchronised again.
- PLC-like simulation: RUN, PAUSE, scan by scan, activity times, transitions fired by hand, inputs held or toggled, events log.
- Structured Text with the cf / X method (firing conditions, then steps, then timers, then stored and continuous actions), checked scan by scan against the simulation.
- Save / load projects (JSON, fully checked before loading), PDF export with contents, variables, grafcets and ST code.
- Works offline, on computer and phone; no external resources.
- Fix (14 October): on a phone, the exported PDF no longer gets ".json" added to its name.
- The tool now opens on an empty project (one grafcet G1 with an initial step 0); the examples stay in the Examples list.
- Your work in progress is kept in this browser and comes back at your next visit (a tab closed by mistake); New starts again. Nothing leaves your computer; use Save to keep a project.
- Cleaner drawing: return links under the same AND bar no longer overlap, go around steps, and leave on the side where the transition stands; a dragged element snaps onto the axis of the element linked to it.
- New example "Ressource commune": one shared step used by two AND convergences.

## PDF Compressor

### v1.5.3 (December 2026)
- First public version. Makes PDF files smaller, 100 % offline, in one HTML file (network connections blocked); embedded libraries: pdf.js 6.5.438 (Apache-2.0), pdf-lib 1.17.1 (MIT), fflate 0.8.3 (MIT), with their full licences and SHA-256 fingerprints in the About window. French / English.
- Two modes: Administrative documents (only simple embedded JPEG photos are recompressed; text, links, forms and bookmarks are kept) and Paper scans (pages that hold only a scan become images when smaller). Levels Normal (default), Strong, Maximum, chosen with buttons that explain themselves on hover. Settings are written in the output file name (e.g. `invoice_compressed_admin-normal.pdf`).
- Safety first: a PDF where a digital signature is detected is never modified, unless you explicitly allow a watermark; protected PDFs are kept unless you allow them to be rebuilt; every output is reopened and checked page by page (pages, size, exact text, links, form fields, bookmarks, rendering, watermark present on every page), and the report says which checks were made; when in doubt the original is kept, under its own name, and nothing is downloaded automatically; a file is never replaced by a larger one (except with a watermark); nothing is ever overwritten; sensitive options are never remembered.
- Watermark laid over the page or merged into the pixels; batches, whole folders, ZIP or direct writing to a folder (some browsers); detailed report.
- Limits, said in the help: not a universal PDF optimiser (the gain depends on the images present); converted pages lose their selectable text; signatures are detected from the file structure, which says nothing about their legal validity; a watermark is not a protection; 500 MB and 3,000 pages per file; the browser does not start two downloads in a row on its own (click Download).
- Reviewed by four external AI audits; every finding was reproduced before being corrected, then covered by automated tests (acceptance cases, real-window downloads in Chrome, charter checks).

## Robot Architect

### v1.1.3 beta (January 2027)
- Factory view: the tone mapping of the 3D view (colours and light) is working again. Since v1.0.0 a misplaced comment had switched it off; highlights on the covers no longer saturate. The self-test now checks the renderer settings when the factory view is open.

### v1.1.2 beta (December 2026)
- 6-axis arm with a tall base: the base is now a fixed column, and only a compact turret turns with axis 1 (before, 60 % of the base height turned). Nothing changes at the default dimensions, and tool positions are the same: existing programs and files are unaffected.

### v1.1.1 beta (December 2026)
- Factory view, 6-axis arm: the covers now follow every dimension. The forearm stays attached to the elbow whatever the elbow offset, the base body sits on its foot plate, the turret motor no longer sticks out of a low base, and very small robots keep slim covers (all four architectures).

### v1.1.0 beta (December 2026)
- Program pointers, as on a robot controller: during playback, ▶ marks the line being executed (main pointer) and ▷ the next line, already read (advance pointer, simplified to one line). The advance line turns green when the controller needs it to pass near the point without stopping.
- Animated daisy: the move being executed is drawn thicker, a dot runs along it at the pace of the robot, and rings show the point aimed at and the next one.
- Works in play, pause, loop and with the time slider; Stop clears the pointers. Self-test: 167 checks.

### v1.0.0 beta (November 2026)
- First public version: explore and compare robot architectures (6-axis arm, with an optional linear track; SCARA; cartesian gantry; CoreXY with or without Z), with their dimensions, axis limits and speeds. English / French, in one file that works offline.
- Kinematic diagram (Diagram) or 3D view of a plausible robot built on the same chain (Factory, three.js r187, needs WebGL), with the kinematic diagram drawn over translucent covers on request. Front, Top, Side and 3D views, workspace sample, joint or X Y Z jogging, singularities with prepared demonstrations, CSV replay of recorded motor positions.
- Program: taught points (same name = same point), PTP, LIN and CIRC moves (via point), passes near a point (near, medium, far), motion laws, cycle time, curves of axis positions, speeds and accelerations and of the tool speed and acceleration, summary with the warnings a real robot would act on (speed or acceleration beyond the limits). JSON and CSV files.
- Four worked examples, one per architecture, with what to watch.
- Export: PNG picture, copy of the picture, and a PDF report (robot, program daisy and points, cycle summary, program as text in a neutral syntax, curves), written by the tool itself without a library.
- Built-in self-test (164 checks): positions against hand calculations and an independent calculation, 3D robot against the calculation, files, examples, PDF writer.
- Simplified model, made for learning: the robot is plausible, not a real model; collisions are not computed; default dimensions and speeds are typical values. The tool says so in its help.
- Reviewed by several external AI audits and a second agent before publication; corrections recorded in the project journal.
- Same version, evening update: Loop box in the Program tab (the cycle plays again and again until Pause or Stop, handy on a phone); the workspace sample (dots) is now shown only outside the Program tab, never in the PDF report, and its box is greyed in the Program tab with an explanation.
- Same version: the 6-axis workspace now shows the wrist centre (crossing of axes 4, 5, 6), as on makers' data sheets. The dots are denser on the surfaces of the true 3D volume, like the SCARA, and light amber dots draw the section in the plane of the arm, like the curve of a data sheet; its shape comes from the limits of axes 2 and 3.

## IpyScanner

### v1.8.5 (December 2026)
- Fix: on some networks the PDF report and the map images failed with "PDF: render failed". A device name containing a non-breaking space (or an invisible control character) made the map drawing invalid. Found with the author's browser console, reproduced and fixed; if the map image still cannot be drawn, the PDF is now made without it and says so.
- Beta badge removed: tested on a school network under Windows (December 2026).

### v1.8.4 beta (November 2026)
- First public version, in the new "Desktop tools · download" section: a local network scanner that runs with Python 3.8+ (standard library only) on Windows, Linux or macOS, without administrator rights. The page opens in the browser at 127.0.0.1. English / French.
- Discovery by ping, TCP, ARP, NetBIOS, Bonjour, DNS and UPnP; identification of 31 TCP ports, including industrial ones (102, 502, 1962, 2404, 4840, 20000, 44818), with no industrial protocol frame sent (standard discovery queries and web page titles only); PLC / HMI type guessed from ports, names and vendors; vendor names from the IEEE registration authority lists (MA-L, MA-M, MA-S).
- Map, sortable list, details with ping and port test, persistent inventory with notes, detection of reassigned IP addresses, quick scan, Internet tab on request, offline mode.
- Exports: PDF report, CSV, full backup (JSON), map image (PNG, JPG, SVG).
- Developed and tested in a separate project (versions 1.0 to 1.8.4), tested on a real home network under Windows 10, Windows 11 and Linux (macOS not tested), reviewed by two AI audits (other agents) and a second agent before publication; not yet tested on a school or company network. Full history in CHANGELOG.txt inside the archive.

## Cyber Workshop

### v1.0.1 beta (December 2026)
- New drawing of the machine: feeder, moving belt, marking press, guard with an interlocked sliding door wired to the SAFE box, gear motor with an STO tag in a safety stop, output bin and stack light. In each scenario the door and the person near the machine match the text: when the safety function does not act, the door is closed and the person stands at the loading station.
- Hunt: the "no password" finding on the PLC now leads to the PLC program password, the measure that the laptop and remote-access attacks check.
- Real cases, supermarket refrigeration: the way in is rewritten after the hearing of the director general of ANSSI before the French Senate (21 October 2026): devices exposed directly on the internet and weak passwords. Strong passwords now stop the attack at that step, as do updated or replaced controllers. New fact and source.
- Changing the language in modes 1 and 4 no longer shows the machine in DANGER.
- Rules, NIS 2: the French transposition law was finally adopted by Parliament on 15 December 2026.
- Help: a paragraph on the machine drawing.

### v1.0 beta (November 2026)
- First public version, in beta until the first classroom sessions: industrial cybersecurity for the workshop, in French and English, in one file that works offline.
- Architecture in two choices: standalone machine or plant network; remote maintenance none, through the plant network or by a 4G modem on the machine; guard safety hardwired or on a safety controller (chosen on the SAFE box of the drawing). The drawing shows one switch per zone, the firewalls or their absence, and a colour under each device.
- 1 · Hunt the flaws: observations on each device to judge (flaw or fine), the measure that fixes each flaw, with its production trade-off and the scenarios it stops.
- 2 · Attacks: training scenarios (USB stick, laptop in the cabinet, safety program changed, ransomware, Modbus write, remote access left open through the plant or by 4G modem, operator panel on the internet) in three stages: choose the measures, watch the attack step by step, read the result (prevented, detected, impact, recovery). Real cases tab: Stuxnet (2010), a German steel plant (2014), the Ukrainian power grid (2015), TRITON (2017), ransomware at an aluminium producer (2019), a fuel pipeline stopped as a precaution (2021), a water booster station (2023) and supermarket refrigeration (2026), each with documented facts, open questions and sources, then replayed on the workshop with your measures.
- 3 · Incident drill: two incidents to handle decision by decision, with the clock moving on; the defences set earlier make some right answers possible or harder.
- 4 · Regulation: the essentials of the cybersecurity side of the Machinery Regulation (EU) 2023/1230 (applies 20 January 2027), the Cyber Resilience Act and NIS 2, read on the official texts, then twelve cases to decide.
- Protection bar above the drawing (measures in place, attacks stopped), bilingual text report, rules and sources in every mode. Simplified, deterministic model, made for learning: the tool says so.
- Audited by several external reviews before publication; corrections recorded in the project journal.

## Cyber Réflexes

### v1.6.1 (December 2026, checked by an independent Claude agent)
- Content check against the Swiss leaflet "Les 5 règles pour votre sécurité numérique" (Swiss Crime Prevention, December 2025), done by an independent Claude agent; every point checked against French official sources (CNIL, ANSSI, Cybermalveillance.gouv.fr). No error found; small precisions only. The leaflet itself is not cited: nothing is taken from it word for word, and some of its advice is not followed in France (password written down, regular full scan, "two media" backups).
- Module 2: official length guide for passwords (at least 12 characters of 4 types, or a passphrase of unrelated words, CNIL example: at least 7 words); avoid names, dates and well-known sentences; no sticky notes, text files or email drafts for passwords. Glossary "Phrase de passe" updated.
- Module 4: the built-in antivirus (Microsoft Defender) or the one installed instead, and the firewall, must stay on and up to date; installing another antivirus normally turns Defender off, so do not stack two.
- Module 5: phone code not 0000 or 1234; automatic lock after a few minutes of inactivity.
- Module 11: car comparison to remember the basics (backup = seat belt, updates = servicing, password and two-factor = key and anti-theft, vigilance = careful driving).
- "J’ai ouvert une pièce jointe douteuse": on a personal device, disconnect it, update the antivirus and run a full scan.
- Glossary "Règle 3-2-1": "one copy off site", in line with module 7. 4 new sources (CNIL 2022, Cybermalveillance virus sheet, CNIL/ANSSI mobile sheet, Microsoft Learn).
- Counters unchanged (15 modules, 64 lessons, 64 questions, 10 situations, 72 terms, 11 sheets). Storage schema and key unchanged.

### v1.6.0 (November 2026, audited by ChatGPT and a second reviewer)
- New "What to do if…?" sheet: "On m’annonce une fuite de mes données" (I am told my data has leaked), based on the CNIL and Cybermalveillance.gouv.fr: read and keep the notice without clicking its links, change a leaked password everywhere it was used, two-factor authentication, bank and direct-debit checks, fake bank adviser who knows your IBAN, FICOBA check on impots.gouv.fr, fake "data protection leagues" offering to delete your data, where to complain (CNIL, police or gendarmerie).
- No private breach-checking site is named: the CNIL advises against sites that claim to hold the stolen data. The sheet points to the organisation concerned, the press, the CNIL and Cybermalveillance.gouv.fr instead.
- CNIL advice link added to "Où signaler ou porter plainte ?"; 5 new official sources (CNIL, Cybermalveillance.gouv.fr).
- 11 "What to do if…?" sheets; lessons, questions, situations and glossary unchanged (64, 64, 10, 72). Storage schema and key unchanged.
- After two external audits (same version): the mobile menu can no longer be reached with the keyboard while closed; opening it moves the focus inside and keeps it there, closing it returns the focus to the menu button; Escape no longer closes the menu behind the About box. Progress saved in the browser is now checked as strictly as an imported file (a damaged entry could stop a quiz from showing); imported backup settings must be true or false. A message appears if the browser cannot save progress. The native file control under "Importer ma progression" is hidden (the button remains, with a visible focus). Module 13 and the "Filmer, partager, publier" lab now state that for a minor, the person's own consent is not enough to publish their image: written permission from the parents or legal guardian is required (service-public.gouv.fr).

### v1.5.0 (November 2026, audited by ChatGPT)
- New module 15 "Email: sending, attaching, knowing who reads": To / Cc / Bcc and group mailings (exposed addresses are a personal-data disclosure), forwarding whole threads, attachments and sharing links (right file, hidden comments and metadata, sensitive documents, link rights), writing and replying calmly, out-of-office messages, employer access to a professional mailbox (French case law, messages marked "Personnel"), right to disconnect (Labour Code; civil-service telework agreement of 13 July 2021).
- 4 new questions with explanations for each wrong answer, 5 new glossary terms, 3 new official sources (CNIL, civil service, INRS).
- Fixed: the glossary listed "Copie immuable" twice.
- After the ChatGPT audit: personal emails and personal files now follow two distinct rules (as stated by the CNIL: a personal email can only be read with a court order or during a judicial investigation; the "in the employee's presence" rule applies to personal files); third-party rights mentioned for the right of access; PDF export must be checked for comments and metadata; mailing lists must be set to hide members' addresses; express path counts updated to fifteen questions; "15 modules" on the home card; ARIA group role on the context selector.
- Credits: code by ChatGPT (OpenAI) up to v1.4, then Claude (Anthropic); review and audit by Claude up to v1.4, then ChatGPT.
- 64 lessons, 64 questions, 10 situations, 72 glossary terms.
- Update of 23 November 2026 (same version, after a ChatGPT remark): module 9 now states "one account, one person" (never lend your password or session, even to a colleague) and gives the lock shortcuts (Windows + L, Ctrl + Cmd + Q).

### v1.4.0 (November 2026)
- Two new modules on digital citizenship: image rights (module 13) and cyberbullying (module 14), with two new labs: "Film, share, publish" and "The discussion thread".
- Phones in schools: rule updated to the law of 24 August 2026 (article L. 511-5 of the French education code), including the special case of higher-education students in lycées (BTS).
- Express path: a seventh reflex ("Do not amplify harm") and 14 questions.
- Each wrong answer now explains why that choice does not work; answers are reshuffled when a quiz is restarted.
- Progress can be exported to a local .json file and imported back (checked on import); nothing is sent.
- Tips adapted to the chosen context (home, work or both); official reporting services added to the sources (33700, Signal Spam, PHAROS, THESEE, Perceval).
- 60 lessons, 60 questions, 10 situations, 68 glossary terms.
- Update of 22 November 2026 (same version): module 6 now explains when private browsing is a good reflex (shared computers) and what it does not do (it does not make you anonymous), and what the Tor browser does and does not do.
- Idea and specification: Philippe RAYMOND. Code: ChatGPT (OpenAI). Review and audit: Claude (Anthropic).

### v1.2.4 (November 2026)
- First public version: a cybersecurity awareness course in French, outside the industrial sciences programme, in its own "Digital culture" section of the home page.
- 12 modules (52 lessons, 52 questions), an express path, 10 situations to solve, 8 "what to do if…" sheets, a backup simulator (3-2-1 rule), a 48-term glossary and a printable personal report.
- One HTML file, works offline, no external resources; progress stays in the browser, nothing is sent.
- Idea and specification: Philippe RAYMOND. Code: ChatGPT (OpenAI). Review and audit: Claude (Anthropic).

## Fluid Power

### v0.7.0 beta (November 2026)
- First public version, in beta: draw pneumatic or hydraulic circuits with ISO 1219 symbols and watch them run. One technology per project (New asks which).
- Pneumatics: supply, service units (filter, regulator, lubricator), 2/2 to 5/3 valves with the controls of your choice, flow and check valves, OR / AND, cylinders (single and double acting, through rod, tandem, rodless, rod lock), gripper, air motor, vacuum (venturi, pump, cup), gauges, flowmeter, pressure switch, sensors.
- Hydraulics: power unit or pump with motor, fixed or variable pump, relief, reducing, sequence and counterbalance valves, 2/2, 3/2, 4/2 and 4/3 valves (four centres), throttle, one-way and compensated flow control, check and piloted check valves, accumulator, return filter with bypass, cylinders, hydraulic motor.
- Simulation: pressures in colour (bar g, relative to the atmosphere), flows in the pipes, cylinders that move with their load, mounting and friction, limit valves and magnetic sensors, buttons held or locked, coils and manual overrides.
- Oil heating: the losses of the throttled oil heat one tank (20 l by default, natural cooling by its walls); thermal time can be sped up to see it in seconds.
- Curves: displacement-step diagram, pressures and speeds, "pressure and speed" view of a cylinder, cursors, CSV and PNG; save a run and reopen it later.
- 27 examples: P01 to P12 (pneumatics, including a cascade and an industrial forming machine), H01 to H13 (hydraulics, including a goods lift).
- Automatic ISO 1219-2 tags (1A1, 1V1, 1s1, 1YV1-a…), checks while you draw (open ports, missing relief valve…), PDF export (A4 or A3) with the parts list and their settings, PNG and SVG images.
- Save / open projects (JSON, checked and repaired when opened); your work in progress comes back at your next visit. Works offline, on computer and phone (double-tap replaces right-click on a touch screen); no external resources.
- The physics is simplified on purpose: right direction and order of magnitude, not a sizing calculation.

## SysML Starter

### v0.7.1 beta (October 2026)
- First public version, in beta: describe a machine by answering simple questions (9-step guide) and the six SysML v1 diagrams build themselves: requirements (req), block definition (bdd), internal blocks (ibd), use cases (uc), state machine (stm, with a Simulate mode) and sequence (sd).
- One model for all diagrams: renaming or deleting a part, an actor, a state or a message updates every diagram.
- Click any element of a diagram to get its explanation and settings; checks point out what is missing (they check the form, not the technical correctness).
- Five examples, from simple to complete (night light, electric toothbrush, USB power bank, capsule coffee machine, PET bottle recycler), to load at once or to watch being built step by step.
- Choose the diagrams your project needs: unticked diagrams leave the guide, the checks and the PDF, nothing is deleted.
- Export: copy image, PNG, A3 PDF file (large diagrams are split into parts); save / open projects (JSON, checked and repaired when opened).
- French and English; made for a computer or a tablet (768 px and more); works offline, no external resources.

## Flowchart to ST

### v1.2 (October 2026)
- **Trace timing** (update): memory variables are now dated when their block runs inside the scan (scan start + 0.25 ms input reading + 0.05 ms per block), not at the start of the scan. Zoomed in, the trace shows each scan's grey I (reading inputs) and O (writing outputs) bands, and in a periodic task the waiting time until the next tick.
- **ELSIF option**: tick "ELSIF" in the Body panel to write ELSE + IF as ELSIF, with a single END_IF (handy for IF / ELSE IF cascades).
- **OVF tag**: when an integer goes out of its type range, it wraps around as on a real PLC; when a REAL or LREAL goes beyond its range, it becomes +INF or -INF (IEEE 754) instead of stopping the simulation. In both cases an orange OVF tag appears next to the variable in the Watch (cleared by Reset).
- **Base 16 / base 2**: hover an integer value in the Watch to see it in decimal, hexadecimal and binary, updated live.
- **IEEE 754**: hover a REAL or LREAL value to see how it is stored: value → IEEE 754 code (hexadecimal, sign, exponent, mantissa) → value read back, digit by digit (0.1 comes back as 0.100000001490116119384765625).
- **Stricter checks**: a badly written duration (T#1s5, '1sXYZ') is now refused with a clear message instead of being guessed; a damaged or hand-edited project file is fully checked before loading, and the current project is kept if it is invalid.
- **True REAL precision**: REAL is now computed in 32 bits like on a real PLC (about 7 significant digits: 16777216.0 + 1.0 stays 16777216.0); LREAL stays 64 bits.

### v1.1 (October 2026)
- Trace: timing diagrams of up to 8 variables (inputs and outputs of function blocks included), trigger on a rising or falling edge, cursor, zoom, export PDF / image / CSV.
- Types guessed from conditions and comparisons (BOOL, REAL, TIME).
- Copy / paste of blocks in the flowchart fixed.
- Works offline, on computer and phone; no external resources.

### v1.0 (October 2026)
- First version: structured flowchart → IEC 61131-3 Structured Text, PLC-like simulation (cyclic or periodic task, watchdog), Watch, PDF export.
