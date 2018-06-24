The _DotRenderer_ is a fromtend for _ComponentDetective_

It supports parsing calling the _ComponentDetective_ crawler and output it's findings as a [graphviz dot-file](http://www.graphviz.org/). 

Currently there are not many options.
 * The parameter **--folder** to _ComponentDetective.DotRender.exe_ is required and should point to the root directory where the crawler should start it's search.
 * The parameter **--target** is optional. If given, the output will be written to this file.
 * All References to standard-libraries (Microsoft.* and System.*) will be filtered from the output.
 * Solutions (*.sln) are always represented as "doubleoctagon"
 * Projects (*.??proj) are always represented as "octagon" 
 * referenced libraries are always represented as "ellipse"

The current output for the parsing of this project looks like:

![A sample dot rendering](https://raw.githubusercontent.com/nils-a/ComponentDetective/master/doc/demo-dot-rendering.png)