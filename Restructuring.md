We want to split the big Xtext repository into multiple smaller ones. The following is the proposed list of individual repositories and their contents.

## xbase-lib
The runtime libraries for xbase languages

 * org.eclipse.xtext.xbase.lib
 * org.eclipse.xtext.xbase.lib.gwt
 * org.eclipse.xtext.xbase.lib.slim
 * org.eclipse.xtend2.lib
 * org.eclipse.xtend.lib
 * org.eclipse.xtend.lib.gwt
 * org.eclipse.xtend.lib.gwt.test
 * org.eclipse.xtend.lib.macro

This bits should have a standard java build (Gradle or Maven)

## xtext-core
The core components consisting of the general platform independent bits for building language infrastructure.

 * org.eclipse.xtext
 * org.eclipse.xtext.ide
 * org.eclipse.xtext.util
 * org.eclipse.xtext.xtext.generator
 * org.eclipse.xtext.xtext.wizard

This bits should have a standard java build (Gradle or Maven)

## xtext-extras
 * org.eclipse.xtext.common.types
 * org.eclipse.xtext.common.types.tests
 * org.eclipse.xtext.ecore
 * org.eclipse.xtext.java
 * org.eclipse.xtext.java.tests
 * org.eclipse.xtext.language-generator
 * org.eclipse.xtext.smap
 * org.eclipse.xtext.tests (deps to e.g. xtext.ecore)
 * org.eclipse.xtext.testlanguages
 * org.eclipse.xtext.testlanguages.ide
 * org.eclipse.xtext.purexbase
 * org.eclipse.xtext.xbase
 * org.eclipse.xtext.xbase.ide
 * org.eclipse.xtext.builder.standalone (to be deprecated)
 * org.eclipse.xtext.generator (to be deprecated)

This bits should have a standard java build (Gradle or Maven)

## xtext-eclipse
The Eclipse UI and Equinox specific parts.

 * All feature projects
 * org.eclipse.xtext.activities
 * org.eclipse.xtext.common.types.edit
 * org.eclipse.xtext.common.types.shared
 * org.eclipse.xtext.common.types.shared.jdt38
 * org.eclipse.xtext.common.types.ui
 * org.eclipse.xtext.compatibility.galileo
 * org.eclipse.xtext.builder
 * org.eclipse.xtext.builder.tests
 * org.eclipse.xtext.junit4
 * org.eclipse.xtext.junit4.tests
 * org.eclipse.xtext.ui
 * org.eclipse.xtext.ui.codetemplates.tests
 * org.eclipse.xtext.ui.tests
 * org.eclipse.xtext.ui.codetemplates
 * org.eclipse.xtext.ui.codetemplates.ui
 * org.eclipse.xtext.ui.ecore
 * org.eclipse.xtext.ui.shared
 * org.eclipse.xtext.xtext.ui
 * org.eclipse.xtext.xtext.ui.graph
 * org.eclipse.xtext.xtext.ui.examples
 * org.eclipse.xtext.xtext.ui.examples-container
 * org.eclipse.xtext.xtext.ui.graph.tests
 * org.eclipse.xtext.xtext.ui.tests
 * org.eclipse.xtext.testlanguages.ui
 * org.eclipse.xtext.logging
 * org.eclipse.xtext.m2e
 * org.eclipse.xtext.purexbase.ui
 * org.eclipse.xtext.purexbase.tests
 * org.eclipse.xtext.xbase.ui
 * org.eclipse.xtext.xbase.junit
 * org.eclipse.xtext.xbase.tests
 * org.eclipse.xtext.xbase.testlanguages
 * org.eclipse.xtext.xbase.testlanguages.ui
 * org.eclipse.xtext.xbase.ui.tests

## xtext-web
The web editor specific parts, inlcuding the JS parts as well as the REST APIs to consume language services.

 * web
 * org.eclipse.xtext.web
 * org.eclipse.xtext.web.example.jetty
 * org.eclipse.xtext.web.example.statemachine
 * org.eclipse.xtext.web.example.statemachine.ide
 * org.eclipse.xtext.web.servlet
 * org.eclipse.xtext.xbase.web

This bits should have a standard java build (Gradle or Maven)

## xtext-maven
The maven plug-ins

 * org.eclipse.xtext.parent
 * org.eclipse.xtext.target
 * org.eclipse.xtext.tycho.parent
 * org.eclipse.xtext.tycho.tests.parent
 * org.eclipse.xtext.xtext.maven
 * org.eclipse.xtend.maven.android.archetype
 * org.eclipse.xtend.maven.archetype
 * org.eclipse.xtend.maven.plugin
 * org.eclipse.xtext.maven.plugin

## xtext-intellij
The intellij support

 * intellij
 * org.eclipse.xtend.idea
 * org.eclipse.xtend.idea.tests
 * org.eclipse.xtext.core.idea.tests
 * org.eclipse.xtext.idea
 * org.eclipse.xtext.idea.common.types.tests
 * org.eclipse.xtext.idea.example.entities
 * org.eclipse.xtext.idea.example.entities.ide
 * org.eclipse.xtext.idea.example.entities.idea
 * org.eclipse.xtext.idea.example.entities.tests
 * org.eclipse.xtext.idea.example.entities.ui
 * org.eclipse.xtext.idea.generator
 * org.eclipse.xtext.idea.junit
 * org.eclipse.xtext.idea.sdomain
 * org.eclipse.xtext.idea.sdomain.idea
 * org.eclipse.xtext.idea.sdomain.idea.tests
 * org.eclipse.xtext.idea.sdomain.tests
 * org.eclipse.xtext.idea.sdomain.ui
 * org.eclipse.xtext.purexbase.idea
 * org.eclipse.xtext.testlanguages.idea
 * org.eclipse.xtext.xbase.idea.tests
 * org.eclipse.xtext.xtext.idea
 * org.eclipse.xtext.xtext.idea.tests

## xtend
Everything Xtend related (incl. maven, eclipse and intellij specific parts)

 * org.eclipse.xtend.standalone
 * org.eclipse.xtend.core
 * org.eclipse.xtend.ide
 * org.eclipse.xtend.ide.common
 * org.eclipse.xtend.m2e
 * org.eclipse.xtend.swtbot
 * org.eclipse.xtend.caliper.tests
 * org.eclipse.xtend.core.tests
 * org.eclipse.xtend.core.tests.java8
 * org.eclipse.xtend.ide.swtbot.tests
 * org.eclipse.xtend.ide.tests
 * org.eclipse.xtend.ide.tests.data
 * org.eclipse.xtend.performance.tests

## xtext-website
The website hosted under eclipse.org/xtext

## xtend-website
The website hosted under eclipse.org/xtend