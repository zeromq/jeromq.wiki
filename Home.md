Welcome to the jeromq wiki!

## Guide

Please read the [bible](http://zguide.zeromq.org/) first.

JeroMQ ported guide [examples](https://github.com/miniway/jeromq/tree/master/src/test/java/guide). I just changed the namespace from org.zeromq to org.jeromq and removed '\u0000' terminated string.

## Cautions

* Context.term() must be called before interrupting a thread by Thread.interrupt. Otherwise internal pipe which is used to signal ZMQ commands will be shutdown unexpectedly.  

