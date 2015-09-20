#Enhanced Task
Gradle supports enhanced tasks, which are tasks that have their own properties and methods. 

## Defining tasks
There are a few variations on the style for task definition:

    task hello << {
       println "hello"
    }

    task(hello) << {
       println "hello"
    }
    task(copy, type: Copy) {
       from(file('srcDir'))
       into(buildDir)
    }

    // using strings for task names
    task('hello') << {
       println "hello"
    }
    task('copy', type: Copy) {
       from(file('srcDir'))
       into(buildDir)
    }
    // alternative syntax
    tasks.create(name: 'hello') << {
        println "hello"
    }
    tasks.create(name: 'copy', type: Copy) {
        from(file('srcDir'))
        into(buildDir)
    }

## Locate Task
Each task is available as a property of the project, using the task name as the property name, or are available through the tasks collection.

    task hello

    println hello.name
    println project.hello.name

    println tasks.hello.name
    println tasks['hello'].name

Access tasks from any project using the task's path using the tasks.getByPath() method, or call the getByPath() method with a task name, or a relative path, or an absolute path.

    project(':projectA') {
        task hello
    }
    task hello
    println tasks.getByPath('hello').path
    println tasks.getByPath(':hello').path
    println tasks.getByPath('projectA:hello').path
    println tasks.getByPath(':projectA:hello').path

## Configure Task
 To create a Copy task for your build, you can declare in your build script

    task myCopy(type: Copy) //Create a copy task with no default behavior, then can configure it using its API

    Copy myCopy = task(myCopy, type: Copy)  //configure via API
    myCopy.from 'resources'
    myCopy.into 'target'
    myCopy.include('**/*.txt', '**/*.xml', '**/*.properties')

    myCopy {  //configure via closure
       from 'resources'
       into 'target'
       include('**/*.txt', '**/*.xml', '**/*.properties')
    }

    task copy(type: Copy) {  // define and configure via closure
       description 'Copies the resource directory to the target directory.' //for all task
       from 'resources'
       into 'target'
       include('**/*.txt', '**/*.xml', '**/*.properties')
    }

##Add Task's dependencies
Task names can refer to tasks in the same project as the task, or to tasks in other projects. To refer to a task in another project, you prefix the name of the task with the path of the project it belongs to. 

    project('projectA') {
        task taskX(dependsOn: ':projectB:taskY') << {
            println 'taskX'
        }
    }

    project('projectB') {
        task taskY << {
             println 'taskY'
        }
    }

    task taskX << {    println 'taskX' }
    task taskY << {    println 'taskY' }
    taskX.dependsOn taskY   //Use API of Task object
    taskX.dependsOn {  //use Closure which returns a single Task or collection of Task objects
        tasks.findAll { task -> task.name.startsWith('lib') }
    }

## Order Tasks
The tasks should be executed without introducing an explicit dependency between those tasks. There are two ordering rules available: “must run after” and “should run after”. The  “B.mustRunAfter(A)” or “B.shouldRunAfter(A)” does not imply any execution dependency between the tasks.

    taskY.mustRunAfter taskX
    taskY.shouldRunAfter taskX

## Operate Task
 
    task copy(type: Copy)
    task copy(overwrite: true) << {  //replace task
        println('I am the new one.')
    }

    hello.onlyIf { !project.hasProperty('skipHello') } //conditional task running
    hello.enabled = false //skip task

### Skipping tasks that are up-to-date
Each task has an inputs and outputs property, which should be used to declare the inputs and outputs of the task to use Gradle's up-to-date checking (similar to makefile). The task will be skipped if no inputs or outputs changes.

    task transform {
        ext.srcFile = file('mountains.xml')
        ext.destDir = new File(buildDir, 'generated')
        inputs.file srcFile  //skipped if no changes
        outputs.dir destDir
        doLast {
            println "Transforming source file."
            destDir.mkdirs()
            def mountains = new XmlParser().parse(srcFile)
            mountains.mountain.each { mountain ->
                def name = mountain.name[0].text()
                def height = mountain.height[0].text()
                def destFile = new File(destDir, "${name}.txt")
                destFile.text = "$name -> ${height}\n"
            }
        }
   }

##Task Rules
A task behavior depends on a large or infinite number value range of parameters. 

    // gradle -q pingServer1
    tasks.addRule("Pattern: ping<ID>") { String taskName ->
        if (taskName.startsWith("ping")) {
            task(taskName) << {
                println "Pinging: " + (taskName - 'ping')
            }
        }
    }

Rules are not only used when calling tasks from the command line. It can create dependsOn relations on rule based tasks:

    tasks.addRule("Pattern: ping<ID>") { String taskName ->
        if (taskName.startsWith("ping")) {
            task(taskName) << {
               println "Pinging: " + (taskName - 'ping')
            }
        }
    }

    task groupPing {
         dependsOn pingServer1, pingServer2
    }


##Finalizer tasks
Finalizer tasks are automatically added to the task graph when the finalized task is scheduled to run.Finalizer tasks are not executed if the finalized task didn't do any work, for example if it is considered up to date or if a dependent task fails.
  
    task taskX << {    println 'taskX' }
    task taskY << {    println 'taskY' }
    taskX.finalizedBy taskY
