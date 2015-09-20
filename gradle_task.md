#Gradle Task

A task represents some atomic piece of work which a build performs. This might be compiling some classes, creating a JAR, generating Javadoc, or publishing some archives to a repository.

See <a href="https://docs.gradle.org/current/userguide/tutorial_using_tasks.html">Task guide</a> for details.<br/>

Run command: <b>gradle</b> <i>task</i>

###Simple task: 

    // gradle -q hello
    task hello { 
        doLast {
            println 'Hello world!'
        }
    }
    task hello.doLast { //same as task hello { doLast { ...
         println 'Hello world!'
    }
    //shortcut for hello task: << alias of doLast 
    task hello << {
        println 'Hello world!'
    }

###Add Task dependency:  

    // gradle -q intro
    task intro(dependsOn: hello) << {  
       println "I'm Gradle"
    }

###Use variables

    // gradle -q upper
    task upper << {  
        String someString = 'mY_nAmE'
        println "Original: " + someString 
        println "Upper case: " + someString.toUpperCase()
    }

###Dynamic tasks:  

    //gradle -q task1
    4.times { counter ->
        task "task$counter" << {
            println "I'm task number $counter"
       }
    }

###Accessing a task via API: 
 * Each existing task is available as a property of the build script.
 * Add extra task properties: set ext.xxx to an initial value in task.

Example:

    //Add dependency: gradle -q task0
    task0.dependsOn task2, task3;   

    //Add behaviour: gradle -q hello
    task hello << {
       println 'Hello Earth'
    }
    hello.doFirst {
        println 'Hello Venus'
    }
    hello.doLast {
       println 'Hello Mars'
    }
    hello << {
       println 'Hello Jupiter'
    }
    // Add extra task properties
    task myTask {
       ext.myProperty = "myValue"
    }
    task printTaskProperties << {
       println myTask.myProperty
    }

### Using Ant Tasks

    task loadfile << {
        def files = file('../antLoadfileResources').listFiles().sort()
        files.each { File file ->
            if (file.isFile()) {
                ant.loadfile(srcFile: file, property: file.name)
                println " *** $file.name ***"
                println "${ant.properties[file.name]}"
            }
        }
    }

###Using methods
    task checksum << {
        fileList('../antLoadfileResources').each {File file ->
            ant.checksum(file: file, property: "cs_$file.name")
            println "$file.name Checksum: ${ant.properties["cs_$file.name"]}"
        }
    }

    task loadfile << {
       fileList('../antLoadfileResources').each {File file ->
            ant.loadfile(srcFile: file, property: file.name)
            println "I'm fond of $file.name"
        }
    }
    File[] fileList(String dir) {
        file(dir).listFiles({file -> file.isFile() } as FileFilter).sort()
    }

###Default tasks

    // gradle -q: same as  gradle clean run
    defaultTasks 'clean', 'run'
    task clean << {
        println 'Default Cleaning!'
    }
    task run << {
        println 'Default Running!'
    }
    task other << {
        println "I'm not a default task!"
    }

###Configure by DAG
 
    //gradle -q distribution    or     gradle -q release
    task distribution << {
        println "We build the zip with version=$version"
    }
    task release(dependsOn: 'distribution') << {
        println 'We release now'
    }
    gradle.taskGraph.whenReady {taskGraph ->
        if (taskGraph.hasTask(release)) {
            version = '1.0'
        } else {
            version = '1.0-SNAPSHOT'
        }
    }