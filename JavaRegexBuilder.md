Cannot remember the Java regular expression syntax?

This class helps you build the String of Java RegEx.

For Example:

`JavaRegexBuilder.newBuilder().literal("Hello ").lettersIgnoreCase().atLeastOne()
		.literal(" Welcome").anyChar().zeroOrMore().literal(" Visited Times: ")
		.digit().atLeast(6).build();`

returns the String:

`"Hello [a-zA-Z]+ Welcome.* Visited Times: \\d{6,}"`
