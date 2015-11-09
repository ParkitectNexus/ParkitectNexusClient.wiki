- [Introduction](#introduction)
- [Basic Approach](#basic-approach)
- [ModTools Approach](#modtools-approach)
- [ModTools.Debug Approach](#modtoolsdebug-approach)

---

Introduction
------------
Some notes and advices to debug mods.

Basic Approach
--------------
  + Main command `UnityEngine.Debug.Log(...)`
    - or `using UnityEngine;` + `Debug.Log(...)`
  + Logfile: `Parkitect\Parkitect_Data\output_log.txt`

**Consequences:** 

 + you have to open the TXT file manually and scroll to the end
 + you have to reopen the TXT file on each update 
   - or you have to use e.g. "Notepad++" with a "Document monitor" plugin

ModTools Approach
-----------------
  + Main Command: Same as above
  + Open the _"ModTools_" GUI with a _"Console"_ inside the game
    - use the key _BackQuote_ to toggle it
    - or _Circumflex_ on german keyboards
 
**Consequences:**

  + you have to open the _"ModTools Console"_ inside the game
    - you have to scroll downwards if many messages were sent
  + you get red highlighted error messages

[[parkitectLab.modTools] v0.0.3 "Settina Displatos" Download](https://github.com/parkitectLab/modTools/releases/tag/v0.0.3)

ModTools.Debug Approach
-----------------------
  + Main command `Debug.LogMT(string text)`
   - or `Debug.LogMTn(List<string> texts)`
   - or `Debug.LogMT(string[] names, string[] values)`
     - to debug key to value pairs
   + or `Debug.LogMT(string[] names, long[] values, uint mode = 0)`
     - same as above with `mode = 0`
     - get date time by unix timestamp with `mode = 1`
     - get time span output from miliseconds values with `mode = 2`
       -  e.g. if you use `System.Diagnostics.StopWatch`

**Consequences:**

 + you can read your debug messages in the notification bar, by setting `consoleOnly = false`
 + or you can use the previous two approaches too, by setting `consoleOnly = true`

[[parkitectLab.modTools] Debug.cs (2015-11-07)](https://github.com/parkitectLab/modTools/blob/master/ModTools/Debug.cs)