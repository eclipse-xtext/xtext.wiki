# Manage Tycho Version

The Tycho Version must be updated in the following files. 
* In `pom.xml` files the property is `tycho-version`.
* In `p2-deployment.gradle` files the property is `tychoVersion`

**xtext-lib**
* `gradle/p2-deployment.gradle`
* `releng/pom.xml`
* `releng/p2/pom.xml`

**xtext-core**
* `gradle/p2-deployment.gradle`
* `releng/pom.xml`
* `releng/p2/pom.xml`

**xtext-extras**
* `gradle/p2-deployment.gradle`
* `releng/pom.xml`
* `releng/p2/pom.xml`

**xtext-eclipse**
* `releng/org.eclipse.xtext.tycho.parent/pom.xml`
* `org.eclipse.xtext.xtext.ui.examples/projects/domainmodel/org.eclipse.xtext.example.domainmodel.releng/pom.xml`

**xtext-xtend**
* `releng/org.eclipse.xtend.maven.parent/pom.xml`
* `releng/org.eclipse.xtend.tycho.parent/pom.xml`

**xtext-maven**
* `org.eclipse.xtext.maven.parent/pom.xml`
* `org.eclipse.xtext.maven.plugin/src/test/resources/it/generate/aggregate/purexbase/pom.xml`
* `org.eclipse.xtext.maven.plugin/src/test/resources/it/generate/clustering/pom.xml`
* `org.eclipse.xtext.maven.plugin/src/test/resources/it/generate/output-per-source/pom.xml`
* `org.eclipse.xtext.maven.plugin/src/test/resources/it/generate/purexbase/pom.xml`

**xtext-umbrella**
* `releng/org.eclipse.xtext.releng.simrel.tests/pom.xml`
* `releng/org.eclipse.xtext.sdk.parent/pom.xml`
