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