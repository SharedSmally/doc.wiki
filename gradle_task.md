#Gradle Task

Every Gradle build is made up of one or more projects. Each project is made up of one or more tasks. A task represents some atomic piece of work which a build performs. This might be compiling some classes, creating a JAR, generating Javadoc, or publishing some archives to a repository.

See <a href="https://docs.gradle.org/current/userguide/tutorial_using_tasks.html">Task guide</a> for details.<br/>

Run command: <b>gradle</b> <i>task</i>

Examples: 

    //simple task: 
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
