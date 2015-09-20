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
       &nbsp;&nbsp;&nbsp; tasks | projects | libs | dependencies  | api:properties
       &nbsp;&nbsp;&nbsp; task _task_

## Projects & Tasks
Every Gradle build is made up of one or more _**projects**_ and  each project is made of one or more _**tasks**_(similar to Ant _target_). When run a Gradle build using **gradle** command: <b>gradle <i>hello<i></b>, it looks for file **_build.gradle_** (groovy build script DSL) in current directory. Each task runs only **once** for one build.

For most build, 4 basic tasks are defined:_compile_, _compileTest_, _test_, _dist_. Both _dist_ and _test_ depend on the _compile_ task.![Build Task Dependency](https://docs.gradle.org/current/userguide/img/commandLineTutorialTasks.png)


See <a href="gradle_project">Project</a>, <a href="gradle_task">Task</a>, <a href="gradle_enhanced_task">enhanced Task</a>, <a href="https://docs.gradle.org/current/userguide/writing_build_scripts.html">Project guide</a>, or <a href="https://docs.gradle.org/current/userguide/tutorial_using_tasks.html">Task guide</a> and <a href="https://docs.gradle.org/current/userguide/more_about_tasks.html">Task more guide</a> for details.

## Plugins
A _**plugin**_ is an extension to Gradle which configures the project in some way, typically by adding some pre-configured tasks which together do something useful. The source code are in src/main/_lang/package_name_. Some common Plugins:
* <a href="https://plugins.gradle.org/">Gradle Plugins</a>
   * Java: **apply plugin: 'java'**; Common Tasks: _build, clean, check, assemble_
   * Groovy:  **apply plugin: 'groovy'**; Common Tasks: _build, clean, check, assemble_<br/>
      Add dependency: **compile 'org.codehaus.groovy:groovy-all:2.3.10'**
   * War: **apply plugin: 'war'**; Common Task: _build, clean, check, assemble_<br/>
      Gradle look for the source files to include in the WAR file in src/main/webapp. The compiled classes and runtime dependencies are also included in the WEB-INF/classes and WEB-INF/lib directories, respectively.
   * Jetty: **apply plugin: 'jetty'** <br/>
This also applies the War plugin. **gradle jettyRun** runs web application in an embedded Jetty web container, **gradle jettyRunWar** builds the WAR file, and then run it in an embedded web container.
   * C/C++

* <a href="https://grails.org/plugins/">Grails Plugins</a>
   * Spring 
   * Spring Security

## Repositories
A repository is really just a collection of files, organized by group, name and version. It is used to fetch the dependencies of a project, or publish the artifacts of a project, or both.
    
    repositories {   // the repositories: format could be maven, ivy, file, http
        mavenCentral() // Maven central repository
        maven {
            url "http://repo.mycompany.com/maven2"        
            url "../local-repo"  // refer to a local directory
        }
        ivy {
           url "http://repo.mycompany.com/repo"
           url "../local-repo"  // refer to a local directory
        }
    }
    dependencies {    // Add external dependencies: compile,runtime,testCompile,testRuntime 
                      // shortcut form of external dependencies: “group:name:version”.  
        compile group: 'commons-collections', name: 'commons-collections', version: '3.2'
        testCompile group: 'junit', name: 'junit', version: '4.+'
        compile 'org.hibernate:hibernate-core:3.6.7.Final'
    }
    uploadArchives {  // Publish artificats
       repositories {
           flatDir { // local directory
               dirs 'repos'
           }
           ivy { //ivy repository
               credentials {
                   username "username"
                   password "pw"
               }
               url "http://repo.mycompany.com"
           }
           mavenDeployer { // maven repository
               repository(url: "file://localhost/tmp/myRepo/")
           }
       }
    }

##Multi-project
A multi-project build needs the setting file: **_settings.gradle_**  in the root directory of the source tree to specify the projects to be included in the build. For example of 4 projects:

    multiproject/
       api/
       services/webservice/
       shared/
       services/shared/

The corresponding settings file:  **_settings.gradle_** :

    include "shared", "api",  "services:webservice",  "services:shared"

The common configurations for all projects: **_build.gradle_** of the root project

    subprojects {  //only for subprojects, not for root project.
        apply plugin: 'java'
        apply plugin: 'eclipse-wtp'

        repositories {
           mavenCentral()
        }

        dependencies {
            testCompile 'junit:junit:4.12'
        }

        version = '1.0'

        jar {
            manifest.attributes provider: 'gradle'
        }
    }

The dependencies between projects for each project, such as **_api/build.gradle_**:
 
    dependencies {
        compile project(':shared')
    }


##Example:
build.gradle for a jar project:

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
