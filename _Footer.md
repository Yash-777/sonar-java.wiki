> To Skip the Sonar Rules: <sup>[stack](https://stackoverflow.com/a/39109612/5081877)</sup>
 * To Skip Specific rules to a `method`/`class` level use an annotation **`@SuppressWarnings("squid:S2175")`** with the rule id. `@SuppressWarnings({"squid:S2078", "squid:S2076"})` Multiple rules can be separated using `comma`.
 * To Skip all the rules
   * For specific block use [`@SuppressWarnings("all")`](https://github.com/checkstyle/sonar-checkstyle/issues/85).
   * For a specific Line use comment **`//NOSONAR`** that tells SonarQube to ignore all the errors.