1. Subclass `org.ccp.RunModeBase` (or implement `org.ccp.RunMode`)
2. Specify the command-line command name by putting this JCommander annotation above the class: `@Parameters(commandNames="my-command”)`
3. Use the singular `@Parameter` tag on any fields in your subclass to capture command-line info (see the [JCommander docs](http://jcommander.org/))
4. Implement the `run()` method