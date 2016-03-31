## Checks and Constraints

## Running and Reporting

In order to report one or multiple check results to one or multiple reporters, use the `Runner` object. The runner will then execute all checks, report the results to all reporters, and return all results in a programmatic way so you can use it for other purposes (e.g. unit testing).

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
ConsoleReporter(stream: PrintStream)
```

### Markdown Reporter

The markdown reporter is another simple reporter suitable for both, interactive and non-interactive usage. It prints the constraint results to the specified print stream in markdown layout. If you want to store the markdown file, you can wrap a ```FileOutputStream``` into a ```PrintStream```.

```scala
MarkdownReporter(stream: PrintStream)
```

### Log4j Reporter

The log4j reporter is more sophisticated. It serializes all available information about the check, the constraints and the results into a JSON string and logs it to the specified logger using the specified level.

```scala
Log4jReporter(
  logger: Logger = org.apache.log4j.Logger.getLogger("DDQ"), 
  logLevel: Level = org.apache.log4j.Level.INFO
)
```

If you want to collect, parse, evaluate and visualize the results, the ELK stack might be a good fit. Please refer to the [reporting showcase](https://github.com/FRosner/drunken-data-quality/wiki/Reporting-Showcase) for an example setup.


