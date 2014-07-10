This is a [Play Framework](http://www.playframework.com) module, for Scala Play 2.x, to provide integration 
with [Google reCAPTCHA](http://www.google.com/recaptcha) in a reactive (non-blocking) manner.

## Latest Release

|Play reCAPTCHA Module Revision | Supported Play Version | Supported Scala Versions|
|-------------------------------|------------------------|-------------------------|
|TBC                            |2.3.0                   |2.10.4, 2.11.1           |

##How to use
The play-recaptcha module is distributed using Maven Central so it can be easily added as a library dependency in your Play Application's SBT build scripts, as follows:

'''
"com.nappin" %% "play-recaptcha" % "TBC"
'''

Please see this [example application](http://www.github.com/chrisnappin/play-recaptcha-example) for details of
how to use this module in your own Scala Play 2.x web applications. You can download this code and run it in Play, or you can follow the instructions below to add this module to an existing web application.

##Adding play-recaptcha to an existing application
The play-recaptcha module comes with two APIs:
* [High Level API](high-level-api) - that integrates with Play's Form APIs
* [Low Level API](low-level-api) - that has no such dependency

Unless you are using a non-standard approach in your Play 2 Scala applications, the High Level API is the one to use - 
it is much simpler and requires much less code.
