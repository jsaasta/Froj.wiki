# Check out [Examples](https://github.com/jsaasta/Froj/wiki/Examples) in the sidebar.

## The simplest way to get started:
* [Download the .jar under releases](https://github.com/jsaasta/Froj/releases/tag/stable)
* Create file ``helloworld.froj`` with the contents below:

      print "Hello World";

* Run ``java -jar froj.jar ./helloworld.froj``


## Build the .jar from source:

### Makefile

* cd to ``/src``
* run``make compile``

### javac
* cd to `/src`
* run `javac -d ./ ./com/saasta/froj/*.java`
* run `jar -cfm froj.jar ./META-INF/MANIFEST.MF ./com/saasta/froj/*.class`
* Optional: Remove the .class files after creating the .jar:
  * Linux: `rm -f ./com/saasta/froj/*.class`
  * Windows(CMD): `del ./com/saasta/froj/*.class`
  * Windows(PowerShell): `Remove-Item ./com/saasta/froj/*.class`

