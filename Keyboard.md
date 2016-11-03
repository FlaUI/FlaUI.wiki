A keyboard helper class is also available. You can access it by using the static ```Keyboard``` class.<br />
There are three kind of methods:
* Press - Presses the desired key
* Release - Releases the desired key
* Type - Presses and releases the desired key

For input, there are also several types. Either you pass a scan-code or a virtual key-code (there is also an enum ```VirtualKeyShort``` available which helps you with that) and some methods also support entering a char.
For typing an entire string, the ```Write``` method can be used which types the entire string (char-by-char).