ToDo:
 - Use micros() for faster timings
 - use different defines for different morse code tables, up to including 9-signal SOS etc
   - how to deal with different Morse language settings? Define's don't work with libraries in Arduino...
   - possibly combine binary tree with table for the last few signals, to keep size down.
 - UTF-8 and ASCII encoding
   - configurable setting or both simultaneous?
 - Speed auto sense? (would be nice).
   - e.g. average x nr. of shortest and also longest signals for a time?
   - All the time or just when asked to?
   - debounceDelay might interfere
 - Serial command parser example sketch (to change speed and settings on the fly etc) 
 