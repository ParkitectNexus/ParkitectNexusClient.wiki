Some notes and advices to debug mods.

## Basic approach
  * Main command: 
    * `UnityEngine.Debug.Log(string);`
    * or `using UnityEngine;` + `Debug.Log(string);`
  * Logfile: `Parkitect\Parkitect_Data\output_log.txt`

**Consequences:** 

 * you have to open the TXT file manually and scroll to the end
 * you have to reopen the TXT file on each update 
   * or you have to use e.g. _"Notepad++"_ with a _"Document monitor"_ plugin

## ModTools approach
  * Main Command: Same as above
  * Open the _"ModTools_" GUI with a _"Console"_ inside the game
    * use the key _BackQuote_ to toggle it
    * or _Circumflex_ on german keyboards
 
**Consequences:**

  * you have to open the _"ModTools Console"_ inside the game
    * you have to scroll downwards if many messages were sent
  * you get red highlighted error messages

[[parkitectLab.modTools] v0.0.2 "Go Manyger" Download](https://github.com/parkitectLab/modTools/releases/tag/v0.0.2)

**Note: The current release shows the object browser too, the next release will offer a settings window to activate/deactive _"ModTools"_ GUI elements.**


## DebugNotifier approach
  * Main command uses an instance of `new DebugNotifier()`
  * Main command: `_debug.notification(string text)`
   * or `_debug.notification(List<string> texts)`
   * or `_debug.notification(string[] names, string[] values)`
     * to debug key to value pairs
   * or `_debug.notification(string[] names, long[] values, uint mode = 0)`
     * same as above with `mode = 0`
     * get date time by unix timestamp with `mode = 1`
     * get time span output from miliseconds values with `mode = 2`
       *  e.g. if you use `System.Diagnostics.StopWatch`

**Consequences:**

 * you can read your debug messages in the notification bar, by setting `consoleOnly = false`
 * or you can use the previous two approaches too, by setting `consoleOnly = true`

[[parkitectLab.statMaster] DebugNotificer.cs (2015-11-01)](https://github.com/parkitectLab/statMaster/blob/c509e48d9c64e4deab6380809de5ee48104059eb/DebugNotifier.cs)