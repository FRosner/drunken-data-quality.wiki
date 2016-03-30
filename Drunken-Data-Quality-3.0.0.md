## Reporters and the Runner

In order to report one or multiple check results to one or multiple reporters, use the `Runner` object.

```scala
val check1: Check = ???
val check2: Check = ???
val reporter1: Reporter = ???
val reporter2: Reporter = ???
val result = Runner.run(Seq(check1, check2), Seq(reporter1, reporter2)
```

### Console Reporter

The console reporter is a simple reporter meant for interactive usage (e.g. on the Spark shell). It prints checks and constraint results to the specified print stream, coloured by ANSI terminal markup.

```scala
new ConsoleReporter(stream: PrintStream)
```

### Markdown Reporter

### Log4j Reporter

