#Gradle Project
For each project in the build, Gradle creates an object of type Project and associates this Project object with the build script. As the build script executes, it configures this Project object:
   * Any method you call in your build script which is not defined in the build script, is delegated to the Project object.
   * Any property you access in your build script, which is not defined in the build script, is delegated to the Project object.

<table>
<thead><tr>
<td>Name</td>
<td>Type</td>
<td>Default Value</td>
</tr></thead>
<tr>
<td><code class="literal">project</code></td>
<td><a class="ulink" href="https://docs.gradle.org/current/dsl/org.gradle.api.Project.html" target="_top"><code class="classname">Project</code></a></td>
<td>The <code class="classname">Project</code> instance</td>
</tr><tr>
<td><code class="literal">name</code></td>
<td><code class="classname">String</code></td>
<td>The name of the project directory.</td>
</tr><tr>
<td><code class="literal">path</code></td>
<td><code class="classname">String</code></td>
<td>The absolute path of the project.</td>
</tr><tr>
<td><code class="literal">description</code></td>
<td><code class="classname">String</code></td>
<td>A description for the project.</td>
</tr><tr>
<td><code class="literal">projectDir</code></td>
<td><code class="classname">File</code></td>
<td>The directory containing the build script.</td>
</tr><tr>
<td><code class="literal">buildDir</code></td>
<td><code class="classname">File</code></td>
<td><code class="filename"><em class="replaceable"><code>projectDir</code></em>/build</code></td>
</tr><tr>
<td><code class="literal">group</code></td>
<td><code class="classname">Object</code></td>
<td><code class="literal">unspecified</code></td>
</tr><tr>
<td><code class="literal">version</code></td>
<td><code class="classname">Object</code></td>
<td><code class="literal">unspecified</code></td>
</tr><tr>
<td><code class="literal">ant</code></td>
<td><a class="ulink" href="https://docs.gradle.org/current/javadoc/org/gradle/api/AntBuilder.html" target="_top"><code class="classname">AntBuilder</code></a></td>
<td>An <code class="classname">AntBuilder</code> instance</td>
</tr></table></div></div></div></div>

##Gradle Script
When Gradle executes a script, it compiles the script into a class which implements <a class="ulink" href="https://docs.gradle.org/current/dsl/org.gradle.api.Script.html" target="_top">Script</a>. This means that all of the properties and methods declared by the Script interface are available in your script.

There are two kinds of variables that can be declared in a build script: local variables and extra properties.
###Local variables
Local variables are declared with the def keyword. They are only visible in the scope where they have been declared. 

     def dest = "dest"
     task copy(type: Copy) {
        from "source"
        into dest
     }

###Extra properties
Gradle can hold extra user-defined properties. This includes projects, tasks, and source sets. Extra properties can be added, read and set via the owning object's ext property. Alternatively, an ext block can be used to add multiple properties at once.

    ext {
        springVersion = "3.1.0.RELEASE"
        emailNotification = "build@master.org"
    }
    sourceSets.all { ext.purpose = null }
    sourceSets {
        main {   purpose = "production" }
        test {   purpose = "test"   }
        plugin {   purpose = "production" }
    }

    task printProperties << {
        println springVersion
        println emailNotification
        sourceSets.matching { it.purpose == "production" }.each { println it.name }
    }

###Configuring arbitrary objects
You can configure arbitrary objects in the following very readable way.

    task configure << {
        def pos = configure(new java.text.FieldPosition(10)) {
            beginIndex = 1
            endIndex = 5
        }
        println pos.beginIndex
        println pos.endIndex
    }

###Configuring arbitrary objects using an external script
You can also configure arbitrary objects using an external script.
   
    //build.gradle
    task configure << {
         def pos = new java.text.FieldPosition(10)
         // Apply the script
         apply from: 'other.gradle', to: pos
         println pos.beginIndex
         println pos.endIndex
    }

    other.gradle
    // Set properties.
    beginIndex = 1
    endIndex = 5

### Groovy features
Groovy adds lots of useful methods to the standard Java classes. For example, Iterable gets an each method, which iterates over the elements of the Iterable:

    // Iterable gets an each() method
    configurations.runtime.each { File f -> println f }

Groovy automatically converts a property reference into a call to the appropriate getter or setter method.

    // Using a getter method
    println project.buildDir
    println getProject().getBuildDir()

    // Using a setter method
    project.buildDir = 'target'
    getProject().setBuildDir('target')

Optional parentheses on method calls

    test.systemProperty 'some.prop', 'value'
    test.systemProperty('some.prop', 'value')

Map and List literal

    // List literal
    test.includes = ['org/gradle/api/**', 'org/gradle/internal/**']

    List<String> list = new ArrayList<String>()
    list.add('org/gradle/api/**')
    list.add('org/gradle/internal/**')
    test.includes = list

    // Map literal.
    Map<String, String> map = [key1:'value1', key2: 'value2']

    // Groovy coerced named arguments into a single map argument
    apply plugin: 'java'

Closures as the last parameter in a method: the closure can be placed after the method call:
 
    repositories {
         println "in a closure"
    }
    repositories() { println "in a closure" }
    repositories({ println "in a closure" })

Closure delegate:Each closure has a delegate object, which Groovy uses to look up variable and method references which are not local variables or parameters of the closure. Gradle uses this for configuration closures, where the delegate object is set to the object to be configured.

    dependencies {
        assert delegate == project.dependencies
        testCompile('junit:junit:4.12')
        delegate.testCompile('junit:junit:4.12')
    }