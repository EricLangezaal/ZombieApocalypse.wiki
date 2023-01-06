This step-by-step tutorial explains how you can make your plugin hook into ZombieApocalypse, allowing you to make add-ons of your own!

## Adding ZombieApocalypse to your project 
It could be that your IDE complains about not being able to find the version. When you try and build it however, it should be able to load it correctly, so you can safely ignore that. If you want you can also use `master-9c93f32486-1` as a version.

### **Maven**
```XML
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependencies>
    <dependency>
      <groupId>com.github.EricLangezaal</groupId>
      <artifactId>ZombieApocalypse</artifactId>
      <version>master-SNAPSHOT</version>
      <scope>provided</scope>
    </dependency>
</dependencies>
```

### **Gradle**
```Gradle
allprojects {
   repositories {
      maven { url 'https://jitpack.io' }
   }
}

dependencies {
   implementation 'com.github.EricLangezaal:ZombieApocalypse:master-SNAPSHOT'
}
```

## **Set ZombieApocalypse as a (soft)depend**
Add `ZombieApocalypse` as a (soft)depend in your `plugin.yml`. See the snippet below for an example. If you set it as a softdepend, don't forget to actually check if the plugin is present before accessing the API.

```YAML
name: ExamplePlugin
version: 1.0
main: your.main.path.here
depend: [ZombieApocalypse]
```

## **Loading the JavaDoc**
The JitPack dependency actually has Javadocs integrated! To load them in Intellij IDEA, right-click on your `pom.xml` -> Maven -> Download Sources and Documentation. In Eclipse you have to click on your project folder -> Maven -> Download JavaDoc.

## Next -> [Using the Apocalypse API](https://github.com/EricLangezaal/ZombieApocalypse/wiki/Using-the-Apocalypse-API)
