| Configuration | Build System | Layout | OS |
| ------------- | ------------ | ------ | -- |
| Default | None | Plain | Win  |
| Default | None | Plain | Mac |
| Default | None | Maven/Gradle | Win |
| Default | None | Maven/Gradle | Mac |
| Default | Gradle | Plain | Win  |
| Default | Gradle | Plain | Mac |
| Default | Gradle | Maven/Gradle | Win |
| Default | Gradle | Maven/Gradle | Mac |
| Default | Maven | Plain | Win  |
| Default | Maven | Plain | Mac |
| Default | Maven | Maven/Gradle | Win |
| Default | Maven | Maven/Gradle | Mac |

- Wizards
    - Steps to test:
        - Create a project using the wizard
        - Build the project
        - Play with editors
        - Run test cases
        - Check settings
        - Test with java 8 libraries and compile settings
    - OS to test:
        - Windows 
        - Mac  
    - Test Xtext Project:
         - Configurations to test:
            - Default
            - Eclipse (Feature + Update Site)
            - IntelliJ
            - Web
            - Runtime
            - All enabled
         - Build system to test:
            - None
            - Gradle
            - Maven
         - Layouts to test:
            - Plain
            - Maven/Gradle
    - Test Xtext Project from existing Ecore models
    - Test Xtext Domain-Model example
    - Test Simple Arithmetics example
    - Test State-Machine example
    - Test Xtend Active Annotation example
    - Test Xtend wizards for Classes, Interfaces, Enums, Annotations
    - Test Xtend Introductory examples
    - Encoding for all projects should be UTF-8
    - Check MANIFEST.MF, build.properties, plugin.xml for errors and warnings
    - Test navigation to the attached javadoc for libraries: xbase.lib, xtend.lib
- 7 Languages
    - Check that there are not changes after regeneration 
- Verify resolved bugs with v2.10 as the whiteboard
    - Don't verify your issues
    - Move to VERIFIED state after testing