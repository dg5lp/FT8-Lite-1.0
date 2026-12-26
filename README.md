# FT8-Lite 1.0.4 (Beta)

[Official website (English / German)](https://dg5lp.darc.de/)

FT8-Lite is the evolved version of FT8-Helper. It enables fully automated QSO operation in both S/P (Search and Pounce) and CQ modes. By utilizing a UDP interface combined with the capabilities of Quick-Macros (© Gintaras Didzgalvis), the drawbacks of FT8-Helper have been almost entirely eliminated. It allows for complete, automatic control of WSJT-X and WS (formerly Enhanced WSJT-X) without the limitations previously associated with FT8-Helper.

Robot-assisted operation strategies help reduce repetitive work and bring structured automation into QSO execution.

FT8-Lite v1.0.3 (Beta) supports only GA releases WSJT-X 3.0.x and WS 3.2.x. WS (Standard and AL) is supported in English, German, Hungarian and Italian. The size and position of the WSJT-X / WS window can be freely adjusted. It is possible to operate with the "Menu" enabled or disabled; the same applies to the "Band" option under the "View" menu. WSJT-X/WS can be partially or completely covered by other windows, but must not be minimized during operation. Macro commands operate in the background without altering the focus or the mouse position, allowing for the use of other programs during QSO operations. 

-	It is possible to launch two instances of WSJT-X/WS and FT8-Lite.
-	The software searches and initiates the next QSO with the highest probability of success.
-	Calling sequences are terminated after a user-defined maximum number of attempts.
-	Prioritization is based on DX, new grid squares (QRAs), new DXCC entities, and new CQ or ITU zones.
-	Various options are available to specify "wanted" and "blocked" (excluded) callsigns.
-	Although not specifically designed for contesting, the program supports common FT8 and FT4 contests. Fully automated operation during contests is not supported.
  
-	It supports S&P (Search & Pounce), RUN (CQ), and mixed S&P/CQ operating modes. Two CQ/S&P modes are implemented: In "MIX" mode, if no one responds to a CQ call, the software searches for other stations calling CQ and a CQ call is issued again after every completed QSO. In "CQ-Idle" mode, by contrast, a CQ call is only issued when no other stations calling CQ can be found.
  
-	While FT8-Lite configures the most important settings in WSJT-X/WS, some settings must be configured manually before launching FT8-Lite.
-	Stations that have been the subject of more than two unsuccessful QSO attempts are blocked for a set period. This prevents stations from repeatedly calling—whether accidentally or intentionally—and interrupt further QSO operation.

-	Several calling strategies are available: “Best S/N,” “Longest Distance,” “DX Only,” and “Wanted Only.”
-	In addition to the “Wanted” lists in the configuration menu, you can enter call signs directly in the main window; these will then be selected with the highest priority. This list is temporary—the call signs are deleted once QSOs are logged, or when switching bands or FT modes.

## Installation

FT8-Lite is portable freeware. Download the executable and `UdpRecNeuDll.dll` from this repository and place both files in a writable directory, for example `C:\FT8-Lite`. Avoid protected directories such as Program Files. Start WSJT-X/WS first, then FT8-Lite, preferably both with standard user privileges. Configuration and daily event logs are stored in the application directory. Set Windows display scaling and text size to 100%. Dark mode is not recommended. Enable Auto Seq and select CQ:None. See the manuals for the complete setup instructions.

## Release history

### v1.0.4 — 2026-12-26

The issue in v1.0.3, with occurred when dragging windows for a long period, could be resolved.

### v1.0.3 — 2026-12-18
Known issue in v1.0.3:
Dragging a window or selecting text at the beginning of the 15/7.5-second time window can result in a CQ call—or an unexpected call—going unanswered. A solution is currently being worked on.


- Restricted compatibility to GA releases WSJT-X 3.0.x and WS 3.2.x.
- Added support for English, German, Hungarian and Italian in WS (Standard and AL).
- Fixed minor errors.

### v1.0.2
- Added support for German in WS 3.2.1.
- Added a warning when starting in dark mode.

### v1.0.1
- Fixed an issue where the PP (postpone) queue could become too long to clear.
- Tested WSJT-X 3.0.2 and WS 3.2.1 Standard and AL in English.
- Corrected the error message in CQ and MIX modes: Auto Seq must be enabled and CQ:None selected, not CQ:First.

## Feedback

FT8-Lite is a spare-time project by DG5LP and remains in beta. Bug reports and suggestions are welcome at dg5lp@darc.de.
