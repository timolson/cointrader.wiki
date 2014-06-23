1. Subclass `org.ccp.CommandBase` (or implement `org.ccp.Command`)
2. Specify the command name by putting this JCommander annotation above the class: `@Parameters(commandNames="my-command”)`
3. Use the singular `@Parameter` tag on any fields in your subclass to capture command-line info (see [JCommander](http://jcommander.org/) docs)
4. Implement the `run()` method