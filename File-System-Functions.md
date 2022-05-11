# Functions
* readFile(): Pretty much the same as getTextFromFile(), but useful in case the callback is faulty in your build (0.5.1) or missing. Searches for files inside mods/ or your mod folder.
* fileExists(): A good safety net before trying to load sounds or sprites that don't exist, avoiding potential crashes. It quickly checks if a given file exists and returns a boolean value (true or false) confirming it. It uses the same search criteria as readFile().
* readLines(): It does the same as readFile(), except this one will return an array table containing all lines by separate.
* require: A must have for 0.5.2. This one is specially crafted so it loads .lua modules from mods/libs, modfolder/libs or from next to your script. Do not mistake it with loadScript(). Also, it needs a call to deployRequire() to be enabled (it's done at the end of the script for an example).
There's also a bonus: split() and contains() extensions for strings.

## Some examples on how you can use these functions
`if fileExists('sounds/mysound.ogg') then`
  `playSound('mysound', 1); --If the file doesn't exist, you just saved yourself from a crash`
`end`

`local text = readLines('data/randomTips.txt'); --Get all lines from this file in a list`
`for i, line in ipairs(text) do --Let's loop through them!`
  `debugPrint(line);`
`end`

`local JSON = require('JSON');`
`local obj = { a = 1, b = 2, c = 3 };`
`local str = JSON:encode(obj);`
`debugPrint(str); -- Shows '{"a"=1,"b"=2,"c"=3}' if you have the right library`