This page is about using PlaceholderAPI in your own plugin, to either let other plugins use your plugin, or just use placeholders from other plugins in your own.

Please note, that the examples in this page are only available for **PlaceholderAPI 2.0.6 or higher**!

## First steps
Before you can actually make use of PlaceholderAPI, you first have to import it into your project.

### Import with Maven
To import PlaceholderAPI, simply add the following code to your **pom.xml**  
```xml
    <repositories>
        <repository>
            <id>placeholderapi</id>
            <url>http://repo.extendedclip.com/content/repositories/placeholderapi/</url>
        </repository>
    </repositories>
    <dependencies>
        <dependency>
         <groupId>me.clip</groupId>
          <artifactId>placeholderapi</artifactId>
          <version>2.8.7</version>
         <scope>provided</scope>
        </dependency>
    </dependencies>
```

### Import manually
You have to import PlaceholderAPI manually, if you don't use maven.  
The following example shows the manual import in Eclipse:

Rightclick your project and choose "Properties -> Java Build Path".  
Click on "Add external jar" and add the PlaceholderAPI.jar ([Pluginpage](https://www.spigotmc.org/resources/placeholderapi.6245/)) to your project.  
![](https://img.extendedclip.com/02-23-16-11:50:21.png)

### Set PlaceholderAPI as (soft)depend
Next step is going to your plugin.yml and add PlaceholderAPI as a depend or softdepend, depending on if it is optional or not.

**Example**:
```yaml
name: YourPlugin
version: 1.0
author: author
main: your.main.path.here

softdepend: [PlaceholderAPI]
```

## Adding placeholders to PlaceholderAPI
**Note**: If you are not including placeholders from within the dependency, you probably want to create a placeholder expansion. A guide on how to create placeholder expansions can be found [[here|Making-an-own-expansion]]!