### Introduction

Shipkit is a toolkit of shipping it. You have code that wants to be delivered to your clients, Shipkit has tools to help you out:
 - automatic version bumps - don’t waste time managing your version manually
 - automatically generated release notes - offer your customer clean information what changed and why
 - release notes that highlight each individual contributor by name - build engaged community
 - avoiding publishing binaries if nothing changed - respect your customers’ time
 - automatic shipping to Bintray and Maven Central - use every opportunity to give your product to the hands of customers
 - keeping secure tokens safe - masks sensitive values from logging and error messages from underlying tools like git

Great tools for engineers are invisible - you immerse in the flow of coding features, never noticing the machinery that keeps you productive. Focus on code and features, never on release overhead. Shipkit will take care of your releases.

Shipkit offers Gradle plugins that hide most complexity of shipping releases.

### Core use cases

For engineers who have code to ship but no existing automation to make it happen.

| I want to ship  | Shipkit Gradle plugin |
|-----------------|-----------------------|
| Java library    |```org.shipkit.java``` |
| Gradle plugin   |```org.shipkit.gradle-plugin``` |

#### Shipping Gradle plugin

tbd.

#### Shipping Java library

tbd.

### Advanced use cases

For engineers who want to use some parts of Shipkit tooling, but not all. Useful when there is some existing release automation with some gaps that Shipkit can close.

| I want to | Specifically, I need to| Shipkit Gradle plugin |
|-----------|------------------------|-----------------------|
|manage software version|load version from file and bump version|```org.shipkit.versioning-base```|
|manage software version|load, bump version, and push to repo|```org.shipkit.versioning```|
|manage release notes|automatically generate notes|```org.shipkit.release-notes-base```|
|manage release notes|generate notes and push to repo|```org.shipkit.release-notes```|


