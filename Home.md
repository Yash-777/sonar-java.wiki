#### <img src="https://www.sonarsource.com/assets/sonarsource-black-logo-05ca896462d08cc54739bf42e27c778071bdd67301041e4ebcc9206635fe1922.svg" width="191" height="35" alt="SonarSource">

[Sonar Source](https://www.sonarsource.com/products/sonarqube/)<sup>[rules](https://rules.sonarsource.com/)</sup>, making Code Analyzers - Quality software comes from quality code

 * [**SonarQube**](https://www.sonarqube.org/) Continuous Code Quality - Analyze code in your, on-premise CI. For Online Use SonarQube [as a Service](https://sonarcloud.io/about/sq)
 * Use [**Sonarlint**](https://www.sonarlint.org/) which Catches the issues on the fly, in your IDE.

In SonarQube, analyzers contribute rules which are executed on source code to generate issues. There are four [`types of rules`](https://docs.sonarqube.org/latest/user-guide/rules/):

 * Code Smell (Maintainability domain)
 * Bug (Reliability domain)
 * Vulnerability (Security domain)
 * Security Hotspot (Security domain)

----

First [Analysis of a Java Project](https://docs.sonarqube.org/display/PLUG/SonarJava)
 * Install SonarQube Server (see [Setup and Upgrade](https://docs.sonarqube.org/display/SONAR/Setup+and+Upgrade) for more details)
 * Install SonarJava (see [Installing a Plugin](https://docs.sonarqube.org/display/SONAR/Installing+a+Plugin) for more details). By default SonarJava is provided out of the box with SonarQube.
 * Execute analysis: For Maven projects, use the [SonarQube Scanner for Maven](https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Maven) by executing the following command from the root directory of the project:
	```cmd
	mvn sonar:sonar -Dsonar.host.url=[your SonarQube URL]
	  -Dsonar.projectKey=[project key id]
	  -Dsonar.login=[SonarQube as a Service KEY]
	```

---

> Sonar Qube Rule:

 * **[`squid:S1126`](https://sbforge.org/sonar/coding_rules#rule_key=squid%3AS1126)** - ***Return boolean expressions instead of boolean literal***
 * Inappropriate "Collection" calls should not be made (squid:[S2175](https://sbforge.org/sonar/coding_rules#rule_key=squid%3AS2175)) <br />
   SonarJava - Fix Version: 4.12 - Partial semantic with type inference can trigger false.
 <sup>[jira](https://jira.sonarsource.com/browse/SONARJAVA-2393), [Stack](https://stackoverflow.com/q/55812657/5081877)

	```java
	List<String> list = new ArrayList<String>();
	list.add("1");
	Integer integer = Integer.valueOf(1);
	if (list.contains(integer)) { }
	// Noncompliant; always false.
	// list.add(integer) doesn't compile, so this will always return 'false'
	```

 * Inappropriate regular expressions should not be used (squid:[S2639](https://sbforge.org/sonar/coding_rules#rule_key=squid%3AS2639))
   
   Regular expressions are powerful but tricky, and even those long used to using them can make mistakes.
   <br />
   The following should not be used as regular expressions:
   
    * **`.`** - matches any single character. Used in replaceAll, it matches everything
    * **`|`** - normally used as an option delimiter. Used stand-alone, it matches the space between characters
    * File.separator - matches the platform-specific file path delimiter. On Windows, this will be taken as an escape character

	```java	
	String str = "/File|Name.txt";

	String clean = str.replaceAll(".","");
	// Noncompliant; probably meant to remove only dot chars, but returns an empty string
	String clean2 = str.replaceAll("|","_");
	// Noncompliant; yields _/_F_i_l_e_|_N_a_m_e_._t_x_t_
	String clean3 = str.replaceAll(File.separator,"");
	// Noncompliant; exception on Windows
	```

> To Skip the Sonar Rules: <sup>[stack](https://stackoverflow.com/a/39109612/5081877)</sup>
 * For method level use annotation **`@SuppressWarnings("squid:S2175")`** with the rule id.
 * For a specific Line use comment **`//NOSONAR`** to ignore the error.