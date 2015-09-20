# Gradle:
* <a href="">WebSite</a>
* <a href="https://docs.gradle.org/current/userguide/userguide.html">User Guide</a>

## Setup
1. Require **JDK/JRE** via _JAVA_HOME_ environment variable
2. <a href="http://gradle.org/">Download</a> & Install (no need groovy)
3. Add _GRADLE_HOME_/bin to _PATH_ environment variable
4. Run **gradle** [with options via **_GRADLE_OPTS_** and/or **_JAVA_OPTS**_]<br/>
   gradle --help | --gui  | <br/>
       &nbsp;&nbsp;&nbsp; -b/--build-file | -c/--setting-file | <br/> 
       &nbsp;&nbsp;&nbsp; -p/--project-prop | -p/--project-dir | --profile | <br/> 
       &nbsp;&nbsp;&nbsp; tasks | task _task_

## Projects & Tasks
Every Gradle build is made up of one or more _**projects**_ and  each project is made of one or more _**tasks**_(similar to Ant _target_). When run a Gradle build using **gradle** command: <b>gradle <i>hello<i></b>, it looks for file **_build.gradle_** (groovy build script DSL) in current directory. See <a href="gradle_task">Examples</a> or <a href="https://docs.gradle.org/current/userguide/tutorial_using_tasks.html">Task guide</a> for details.

## Plugins
A _**plugin**_ is an extension to Gradle which configures the project in some way, typically by adding some pre-configured tasks which together do something useful. Some common Plugins:
* <a href="https://plugins.gradle.org/">Gradle Plugins</a>
   * Java: **apply plugin: 'java'**; Common Task: _build, clean, check, assemble_
   * C/C++
   * Groovy

* <a href="https://grails.org/plugins/">Grails Plugins</a>
   * Spring 
   * Spring Security

## Repositories
A repository is used to fetch the dependencies of a project, or publish the artifacts of a project, or both.
    
    repositories {   // the repositories
        mavenCentral()
    }
    dependencies {    // Add external dependencies
        compile group: 'commons-collections', name: 'commons-collections', version: '3.2'
        testCompile group: 'junit', name: 'junit', version: '4.+'
    }
    uploadArchives {  // Publish artificats
       repositories {
           flatDir {
               dirs 'repos'
           }
       }
    }

##Example of build.gradle for jar project:

    apply plugin: 'java'
    apply plugin: 'eclipse'

    sourceCompatibility = 1.5
    version = '1.0'
    jar {
        manifest {  //jar manifest file
            attributes 'Implementation-Title': 'Gradle Quickstart',
                       'Implementation-Version': version
        }
    }

    repositories {
        mavenCentral()
    }

    dependencies {
         compile group: 'commons-collections', name: 'commons-collections', version: '3.2'
         testCompile group: 'junit', name: 'junit', version: '4.+'
    }

    test {   // add test properties
       systemProperties 'property': 'value'
    }

    uploadArchives {
       repositories {
           flatDir {
               dirs 'repos'
           }
        }
    }


