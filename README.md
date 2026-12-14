Known issues:
- PP-Qeueu (postopne) can become too long, in which case the list cannot be deleted. 
- Does not work with WSJT-X 3.3.0 Beta, at least with the German-language version.

# FT8-Lite-1.0
FT8-Lite is the evolved version of FT8-Helper. It enables fully automated QSO operation in both S/P (Search and Pounce) and CQ modes. By utilizing a UDP interface combined with the capabilities of Quick-Macros (© Gintaras Didzgalvis), the drawbacks of FT8-Helper have been almost entirely eliminated. It allows for complete, automatic control of WSJT-X and WS (formerly Enhanced WSJT-X) without the limitations previously associated with FT8-Helper.

Robot-assisted operation strategies help reduce repetitive work and bring structured automation into QSO execution.

FT8-Lite is compatible with all versions of WSJT-X and WS from v3.0.0 onwards. The size and position of the WSJT-X / WS window can be freely adjusted. It is possible to operate with the "Menu" enabled or disabled; the same applies to the "Band" option under the "View" menu. WSJT-X can be partially or completely covered by other windows. Macro commands operate in the background without altering the focus or the mouse position, allowing for the use of other programs during QSO operations. Operation with two simultaneous instances of WSJT-X or WS is also supported.

-	It is possible to launch two instances of WSJT-X/WS and FT8-Lite.
-	The software searches and initiates the next QSO with the highest probability of success.
-	Calling sequences are terminated after a user-defined maximum number of attempts.
-	Prioritization is based on DX, new grid squares (QRAs), new DXCC entities, and new CQ or ITU zones.
-	Various options are available to specify "wanted" and "blocked" (excluded) callsigns.
-	Although not specifically designed for contesting, the program supports all common FT8 and FT4 contests.
  
-	It supports S&P (Search & Pounce), RUN (CQ), and mixed S&P/CQ operating modes. Two CQ/S&P modes are implemented: In "MIX" mode, if no one responds to a CQ call, the software searches for other stations calling CQ and a CQ call is issued again after every completed QSO. In "CQ-Idle" mode, by contrast, a CQ call is only issued when no other stations calling CQ can be found.
  
-	While FT8-Lite configures the most important settings in WSJT-X/WS, some settings must be configured manually before launching FT8-Lite.
-	Stations that have been the subject of more than two unsuccessful QSO attempts are blocked for a set period. This prevents stations from repeatedly calling—whether accidentally or intentionally—in an attempt to expose your station as a "robot."

-	Several calling strategies are available: “Best S/N,” “Longest Distance,” “DX Only,” and “Wanted Only.”
-	In addition to the “Wanted” lists in the configuration menu, you can enter call signs directly in the main window; these will then be selected with the highest priority. This list is temporary—the call signs are deleted once QSOs are logged, or when switching bands or FT modes.
