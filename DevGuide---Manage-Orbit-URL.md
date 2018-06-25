Xtext is using usually the latest long term release URL of Eclipse Orbit repositories. However, when new libraries are introduced or upgraded, it could be that a stable or integration build URL has to be used.

This page lists the files which are affected:

## xtext-core

- `gradle/p2-deployment.gradle`
- `releng/releng-target/xtext-core.target.target`
- `org.eclipse.xtext.xtext.wizard/src/org/eclipse/xtext/xtext/wizard/TargetPlatformProject.xtend`
- `org.eclipse.xtext.tests/testdata/wizard-expectations/**/*.target`

## xtext-extras

- `gradle/p2-deployment.gradle`
- `releng/releng-target/xtext-extras.target.target`

## xtext-eclipse

- `releng/org.eclipse.xtext.target/*.target`
- `releng/org.eclipse.xtext.contributor/Xtext.setup`
- `org.eclipse.xtext.xtext.ui.examples/projects/domainmodel/org.eclipse.xtext.example.domainmodel.releng/tp/domainmodel-photon.tpd`
- `org.eclipse.xtext.xtext.ui.examples/projects/domainmodel/org.eclipse.xtext.example.domainmodel.releng/tp/domainmodel-photon.target`

## xtext-xtend

- ` releng/org.eclipse.xtend.target/*.target`

## xtext-umbrella

- `releng/org.eclipse.xtext.sdk.target/org.eclipse.xtext.sdk.target.target`
