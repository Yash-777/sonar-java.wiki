> SonarQube [Rules](https://docs.sonarqube.org/latest/user-guide/rules/) and [Issues](https://docs.sonarqube.org/display/SONARqube71/Issues)

> Bug: Major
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

> Bug: Blocker

 * Resources should be closed in finally block or use try-with-resources (squid:[S2095](https://sbforge.org/sonar/coding_rules#rule_key=squid%3AS2095))