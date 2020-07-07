# Usage notes for getting data from the transmissometer and CTD

Both units are powered by 12VDC. They can be switch with a 
couple inline DPDT switches.  The transmissometer is on the
green wires, and the CTD is on the red wires. 

The KiTTY console program has a couple saved sessions for 
the trasmissometer and CTD called XMISS and CTD, resp.  The
sessions will be logged and saved in a folder on the desktop 
called 'XMISS CTD logs'.

## Transmissometer

* Switch with green wires
* Use the Kitty Session profile named "XMISS"
* Nomimal settings are: XMISS COM3 19200; 
* Data should flow on power up.
* Data is reported every one second.
* Fifth number (floating point) is the absorption coefficient in m^-1

## CTD

* Switch with red wires
* Use the Kitty Session profile named "CTD"
* Nominal settings are: CTD COM9 9600; 
* Type "startnow\r" to begin sending data from the CTD.
* Data is reported every one to two seconds, but there
  is a timestamp from the CTD in the file.

A prompt *should* appear that looks like

<code>
SBE 39
S>
</code>

If it does not appear, try pressing Enter a couple times 
to see if the CTD is on.