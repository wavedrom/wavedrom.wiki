#summary SVG skin for WaveDrom rendering

= Introduction =

WaveDrom rendering engine uses SVG template (skin) to create output diagram.
Effectively the skin contains building blocks (bricks) of different parts of waveform graphics. Each brick is an SVG group with unique id. WaveDrom engine will include template into every diagram picture and build picture referencing to elements with specific ids.

[https://wavedrom.googlecode.com/svn/trunk/unpacked/skins/default.svg]

== Drawing the skin ==

User can define own skin in order to change expression properties of resulted timing diagram. [http://inkscape.org/ Inkscape] editor can be used to draw the skin.



See 
[https://wavedrom.googlecode.com/svn/trunk/unpacked/skins/default.svg default.svg] and [https://wavedrom.googlecode.com/svn/trunk/unpacked/skins/narrow.svg narrow.svg] source for example.

== Packing the skin ==

The source skin SVG need to be converted by [http://wavedrom.googlecode.com/svn/trunk/unpacked/svg2json.pl svg2json.pl] script in order to be used by WaveDrom.

The resulted JSON file much smaller in size and has meta-information needed for WaveDrom to work.

See the example of packed skin: [https://wavedrom.googlecode.com/svn/trunk/skins/default.js default.js] [https://wavedrom.googlecode.com/svn/trunk/skins/narrow.js narrow.js] 