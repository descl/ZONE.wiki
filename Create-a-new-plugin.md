# HowTo create a new plugin

## Create the project source.
You need to create a new maven project under the ZONE-extractor folder. The organisation of the project should be like:
* pom.xml
* src
  *  main
    * java
    * resources
  *  test
    * java
    * resources

[(more informations)](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)

NetBeans can create this for you: File -> New Project -> Maven -> Java Application
* name: **ZONE-plugin-_YourPluginName_**
* Project Location: **[repoPath]/ZONE-extractor**
* Group Id: **org.zoneproject.extractor**
* Version: **1.0-SNAPSHOT**
* Package: **org.zoneproject.extractor.plugin._YourPluginName_**

## Standard POM file:

``
<?xml version="1.0"?>
<project xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd" xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>org.zoneproject.extractor</groupId>
    <artifactId>ZONE-extractor</artifactId>
    <version>1.0-SNAPSHOT</version>
  </parent>
  <groupId>org.zoneproject.extractor</groupId>
  <artifactId>ZONE-plugin-categorization_SVM</artifactId>
  <version>1.0-SNAPSHOT</version>
  <name>ZONE-plugin-categorization_SVM</name>
  
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>2.3.2</version>
        <configuration>
          <source>1.7</source>
          <target>1.7</target>
        </configuration>
      </plugin>
     <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>1.2.1</version>
        <executions>
          <execution>
            <!--Install-->
            <id>install</id>
            <phase>install</phase>
            <goals>  
              <goal>java</goal>  
            </goals>
            <configuration>
              <mainClass>org.zoneproject.extractor.plugin.categorization_svm.Install</mainClass>
            </configuration>
          </execution>
          <!--Run-->

          <execution>
            <goals>
              <goal>exec</goal>
            </goals>
            <configuration>
              <mainClass>org.zoneproject.extractor.plugin.categorization_svm.App</mainClass>
            </configuration>
          </execution>
        </executions>
        <configuration>
          <mainClass>org.zoneproject.extractor.plugin.categorization_svm.App</mainClass>
        </configuration>
      </plugin>
    </plugins>
    <testResources>
      <testResource>
        <directory>src/test/resources/</directory>
      </testResource>
    </testResources>
  </build>
  
  <dependencies>
    <dependency>
      <groupId>org.zoneproject.extractor</groupId>
      <artifactId>ZONE-utils</artifactId>
      <version>1.0-SNAPSHOT</version>
      <scope>compile</scope>
    </dependency>
  </dependencies>
</project>
``