#summary How to insert WaveDrom diagram into HTML, wiki, blogs, etc.

= Introduction =

WaveDrom timing diagrams can be embedded into the web pages, blogs, wiki pages.

= HTML pages =

There are 2 steps to insert WaveDrom diagrams directly into your page:

1. Put following line into your HTML page {{{<header>}}} or {{{<body>}}}:
{{{
<script src="http://wavedrom.googlecode.com/svn/trunk/skins/default.js" type="text/javascript"></script>
<script src="http://wavedrom.googlecode.com/svn/trunk/WaveDrom.js" type="text/javascript"></script>
}}}

2. Set {{{onload}}} event for HTML body.
{{{
<body onload="WaveDrom.ProcessAll()">
}}}

3. Insert Put [WaveJSON] source inside HTML {{{<body>}}} wrapped with {{{<script>}}} tag:

{{{
<script type="WaveDrom">
{ signal : [
  { name: "clk",  wave: "p......" },
  { name: "bus",  wave: "x.34.5x",   data: "head body tail" },
  { name: "wire", wave: "0.1..0." },
]}
</script>
}}}

Script will find all {{{<script type="WaveDrom">}}} instances and insert timing diagram at that point.

[http://jsbin.com/uderuw/3/ jsbin] [http://jsfiddle.net/H7nBn/1/ jsfiddle]

= Presentation engines =
== impress.js ==

http://wavedrom.googlecode.com/svn/trunk/impress.html


= Blogs & Wikis =

Blogger integration: http://wavedrom.blogspot.com/2011/08/wavedrom-digital-timing-diagram-in-your.html