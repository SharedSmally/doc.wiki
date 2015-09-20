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
Every Gradle build is made up of one or more _projects_ and  a list of related _tasks_(similar to Ant _target_). When run a Gradle build using **gradle** command, it looks for file **_build.gradle_** (groovy build script DSL) in current directory. <br/><br/>
Example:
    //simple task: called when running <b>gradle hello</b>
    task hello {
        doLast {
            println 'Hello world!'
        }
    }
    //shortcut for hello task
    task hello << {
        println 'Hello world!'
    }
    // task dependency
    task intro(dependsOn: hello) << {
       println "I'm Gradle"
    }
    // use variables
    task upper << {
        String someString = 'mY_nAmE'
        println "Original: " + someString 
        println "Upper case: " + someString.toUpperCase()
    }
See <a href="https://docs.gradle.org/current/userguide/tutorial_using_tasks.html">Task guide</a> for details.

## Plugins
* <a href="https://plugins.gradle.org/">Gradle Plugins</a>
   * Java: 
   * C/C++
   * Groovy

* <a href="https://grails.org/plugins/">Grails Plugins</a>
   * Spring 
   * Spring Security