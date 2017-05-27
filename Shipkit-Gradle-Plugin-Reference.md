## Shipkit Gradle Plugin Reference

Shipkit offers Gradle plugins that hide most complexity of shipping releases.

### Core use cases

For engineers who have code to ship but no existing automation to make it happen.

| I want to ship  | Shipkit Gradle plugin |
|-----------------|-----------------------|
| Java library    |```org.shipkit.java``` |
| Gradle plugin   |```org.shipkit.gradle-plugin``` |

### Advanced use cases

For engineers who want to use some parts of Shipkit tooling, but not all. Useful when there is some existing release automation with some gaps that Shipkit can close.

| I want to | Specifically, I need to| Shipkit Gradle plugin |
|-----------|------------------------|-----------------------|
|manage software version|load version from file and bump version|```org.shipkit.versioning-base```|
|manage software version|load, bump version, and push to repo|```org.shipkit.versioning```|
|manage changelog|automatically generate changelog|```org.shipkit.changelog-base```|
|manage changelog|generate changelog and push to repo|```org.shipkit.changelog```|



