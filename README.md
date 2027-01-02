# Phil's Toolbox · Industrial Sciences

Free teaching tools for industrial sciences (automation, systems, machining, cybersecurity, simulation), by Philippe RAYMOND.

Official address: https://phil-legacy.github.io/toolbox/

- **Flowchart to ST v1.2**: draw a structured flowchart, get Structured Text, simulate it like a PLC task and record timing diagrams.
- **Grafcet to ST v1.0.2**: draw grafcets (IEC 60848) with forcing orders and macro-steps, check them, simulate them scan by scan, and get Structured Text (cf / X method).
- **Fluid Power v0.7.0 (beta)**: draw pneumatic or hydraulic circuits (ISO 1219 symbols) and watch them run: pressures, flows, cylinders under load, sequences, displacement-step diagram, pressure curves and oil heating; 27 examples (simplified physics, made for learning).
- **SysML Starter v0.7.1 (beta)**: describe a machine by answering simple questions and get the six SysML v1 diagrams (req, bdd, ibd, uc, stm, sd), with explanations, checks, step-by-step examples and PDF export (French / English, computer or tablet).
- **Robot Architect v1.1.3 (beta)**: explore and compare robot architectures (6-axis arm, SCARA, gantry, CoreXY): kinematic diagram or 3D view of a plausible robot (WebGL), workspace, joint or X Y Z jogging, singularities; teach points and program PTP, LIN and CIRC moves with passes near the points, compute the cycle, watch the curves and export a PDF report; four worked examples (English / French).
- **Cyber Workshop v1.0.1 (beta)**: industrial cybersecurity, hands-on: hunt the flaws of a workshop, play attack scenarios against your measures, replay eight real cases, run an incident drill and learn the cybersecurity side of the Machinery Regulation (EU) 2023/1230 (French / English, works offline). Beta: complete and audited, waiting for its first classroom sessions.
- **DCN Universel v1.5.0 (beta 3)**: learn CNC on a 3-axis milling centre and a 2-axis lathe, in one page: operator panel and homing, stock in the vice or the chuck, animated tool presetter, G54, ISO code, preview and cycle with material removal in 3D (simple or HQ rendering, tool zoom, full screen), PDF report; Expert CN gives 133 help sheets, a step-by-step demo and guided exercises (French / English, works offline, computer or tablet). A teaching simulation: it never validates a program for a real machine. Beta: complete and audited, waiting for its first classroom sessions.

Desktop tools (download, run with Python on your computer): see [Download.html](https://phil-legacy.github.io/toolbox/Download.html).

- **IpyScanner v1.8.5**: local network scanner for workshops and labs: finds the devices on your network, recognises PLCs and other industrial devices, draws a map, keeps an inventory with notes and exports a PDF report (Python 3.8+, Windows / Linux / macOS, no administrator rights, English / French). Only scan networks you are authorised to scan.

Revision (in French):

- **STI2D 2I2D · Révisions v1.0.0 (beta)**: a free interactive revision book for the final year of the French STI2D baccalaureate: 21 sheets ordered for each option (AC, ITEC, EE, SIN), figures to handle, 3D views, worked examples, corrected questions, guided problems, a glossary and a mock exam that can be saved to a file or a code and resumed later. Original exercises; no account, no data collected; works offline once the file is saved. Beta: complete and audited, waiting for its first classroom sessions.
- **SIN Lab · ESP32 v1.4.0 (beta)**: a virtual bench for the SIN option of the French STI2D baccalaureate: wire an ESP32 board to sensors, LEDs, relays and motors, write MicroPython and test the circuit in the browser; 21 activities with an automatic check, pin guide, explained errors; no account, no data collected; works offline once the file is saved. It simulates part of MicroPython and idealised components: always check on the real board. Beta: tested on a computer only, not yet compared with a real board nor used in class.

Digital culture (outside industrial sciences):

- **Cyber Réflexes v1.6.1** (in French): a digital safety course in 15 modules (including image rights, cyberbullying and email use at work), with situations to solve, three interactive labs, eleven “What to do if…?” sheets (including a data breach), a glossary and a printable report; works offline, no data collected.

- **PDF Compressor v1.5.3**: make PDF files smaller, offline, in your browser: recompresses embedded photos and scanned pages while keeping text, links and forms; never modifies a PDF where a digital signature is detected; every output is checked page by page and the original is kept when in doubt; optional watermark, batches and whole folders, detailed report (French / English).

What's new in each version: see [CHANGELOG.md](CHANGELOG.md).

Use these tools to learn and prepare. PLC tools (Flowchart to ST, Grafcet to ST): always validate your program in your PLC software (CODESYS…).

© 2026 Philippe RAYMOND · CC BY-NC-ND 4.0 (see LICENSE)
