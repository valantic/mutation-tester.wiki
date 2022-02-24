You can edit the mutation configuration options in your IntelliJ run configurations. The configurations are from [pitest.org](https://pitest.org/quickstart/commandline/) due to the fact we use pitest commandline tools to execute the mutation tests.

![create-configuration](https://github.com/valantic/mutation-tester/blob/main/samples/screenshots/create-configuration.png)


***


### targetClasses

The classes to be mutated. This is expressed as a comma separated list of globs.

For example

«com.mycompany.*» or «com.mycompany.package.*, com.mycompany.packageB.Foo, com.partner.*»


### targetClasses

A comma separated list of globs can be supplied to this parameter to limit the tests available to be run.
If this parameter is not supplied then any test fixture that matched targetClasses may be used, it is
however recommended that this parameter is always explicitly set.

This parameter can be used to point PIT to a top level suite or suites. Custom suites such as
@see <a href="https://github.com/takari/takari-cpsuite">ClassPathSuite</a> are supported. Tests found via these suites can also be limited by the distance filter.


### reportDir

Output directory for the reports


### sourceDirs

Code Source directories


### mutators

List of mutations as group or comma separated list of. See <a href="https://pitest.org/quickstart/mutators">pitest.org/quickstart/mutators</a> for more informations


### timeoutConst

Constant amount of additional time to allow a test to run for (after the application of the timeoutFactor) before considering it to be stuck in an infinite loop.
Defaults to 4000


### outputFormats
Comma separated list of formats in which to write mutation results as the mutations are analysed. Supported formats are HTML, XML, CSV.
Defaults to HTML.


### timestampedReports

PIT will create a date and time stamped folder for its output each time it is run.
This can can make automation difficult, so the behaviour is by default suppressed by passing --timestampedReports=false.


### includeLaunchClasspath

Indicates if the PIT should try to mutate classes on the classpath with which it was launched. If not supplied this flag defaults to true.
If set to false only classes found on the paths specified by the –classPath option will be considered.


### dependencyDistance

PIT can optionally apply an additional filter to the supplied tests, such that only tests a certain distance from a mutated class will be considered for running. e.g A test that directly calls
a method on a mutated class has a distance of 0 , a test that calls a method on a class that uses the mutee as an implementation detail has a distance of 1 etc.
This filter will not work for tests that utilise classes via interfaces, reflection or other methods where the dependencies between classes cannot be determined from the byte code.
The distance filter is particularly useful when performing a targeted mutation test of a subset of classes within a large project as it avoids the overheads of calculating the times and
coverage of tests that cannot exercise the mutees.


### threads

The number of threads to use when mutation testing.


### excludedMethods

List of globs to match against method names. Methods matching the globs will be excluded from mutation.


### excludedClasses

List of globs to match against class names. Matching classes will be excluded from mutation.
Prior to release 1.3.0 tests matching this filter were also excluded from being run.
From 1.3.0 onwards tests are excluded with the excludedTests parameter.


### excludedTests

List of globs to match against test class names.
Matching tests will not be run (note if a test suite includes an excluded class, then it will “leak” back in).


### avoidCallsTo

List of packages and classes which are to be considered outside the scope of mutation. Any lines of code containing calls to these classes will not be mutated.
If a list is not explicitly supplied then PIT will default to a list of common logging packages as follows:
- java.util.logging
- org.apache.log4j
- org.slf4j
- org.apache.commons.logging
If the feature FLOGCALL is disabled, this parameter is ignored and logging calls are also mutated.


### verbose

Output verbose logging. Defaults to off/false.


### timeoutFactor

A factor to apply to the normal runtime of a test when considering if it is stuck in an infinite loop.
Defaults to 1.25


### maxMutationsPerClass

The maximum number of mutations to create per class. Use 0 or -ve number to set no limit.


### jvmArgs

Argument string to use when PIT launches child processes.
This is most commonly used to increase the amount of memory available to the process, but may be used to pass any valid JVM argument.


### jvmPath

The path to tha java executable to be used to launch test with.
If none is supplied defaults to the one pointed to by JAVA_HOME.



### failWhenNoMutations

Whether to throw an error when no mutations found.
Defaults to true

   
### classPath

Comma separated list (yes comma separated - this is admittedly a bit weird for a classpath) of additional classpath entries to use when looking for tests and mutable code.
These will be used in addition to the classpath with which PIT is launched.


### mutableCodePaths

List of classpaths which should be considered to contain mutable code.
If your build maintains separate output directories for tests and production classes this parameter should be set to your code output directory in order to avoid mutating test helper classes
etc.


### testPlugin

Plugin to use to run tests. Defaults to junit.


### includedGroups

Comma separated list of TestNG groups/JUnit categories to include in mutation analysis. Note that only class level categories are supported.


### excludedGroups

Comma separated list of TestNG groups/JUnit categories to exclude from mutation analysis. Note that only class level categories are supported.


### detectInlinedCode

Enabled by default since pitest.org version 0.29.
Flag to indicate if PIT should attempt to detect the inlined code generated by the java compiler in order to implement finally blocks. Each copy of the inlined code would normally be mutated
separately, resulting in multiple identical looking mutations. When inlined code detection is enabled PIT will attempt to spot inlined code and create only a single mutation that mutates all
affected instructions simultaneously.
The algorithm cannot easily distinguish between inlined copies of code, and genuine duplicate instructions on the same line within a finally block.
In the case of any doubt PIT will act cautiously and assume that the code is not inlined.
This will be detected as two separate inlined instructions:
<code>
finally {
int++;
int++;
}
</code>
But this will look confusing so PIT will assume no in-lining is taking place.
<code>
finally {
int++; int++;
}
</code>
This sort of pattern might not be common with integer addition, but things like string concatenation are likely to produce multiple similar instructions on the same line.


### mutationThreshold  

Mutation score threshold below which the build will fail. This is an integer percent (0-100) that represents the fraction of killed mutations out of all mutations.
Please bear in mind that your build may contain equivalent mutations. Careful thought must therefore be given when selecting a threshold.


### coverageThreshold

Line coverage threshold below which the build will fail. This is an integer percent (0-100) that represents the fraction of the project covered by the tests.


### historyInputLocation

Line coverage threshold below which the build will fail. This is an integer percent (0-100) that represents the fraction of the project covered by the tests.


### historyOutputLocation

Path to write history information for incremental analysis. May be the same as historyInputLocation.
