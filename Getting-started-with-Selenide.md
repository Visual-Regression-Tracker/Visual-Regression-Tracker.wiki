Let’s write some tests in Java with **Selenide** and **sdk-java** library for integration with **Visual Regression Tracker**

Libraries used:
* Selenide
* sdk-java

### Prerequisites 
1. Visual regression tracker service up and running. [Setup steps](https://github.com/Visual-Regression-Tracker/Visual-Regression-Tracker#set-up)
1. Clone Selenide example project from [here](https://github.com/selenide-examples/selenide-allure-junit)

### Add maven dependency 
Open `pom.xml` and add `jitpack` repository [more info about jitpack](https://jitpack.io/)
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
add **sdk-java** dependency 
```
<dependency>
    <groupId>com.github.Visual-Regression-Tracker</groupId>
    <artifactId>sdk-java</artifactId>
    <version>${VERSION}</version>
</dependency>
```
![maven dependency](https://github.com/Visual-Regression-Tracker/Visual-Regression-Tracker/blob/master/public/selenide_tutorial/maven_dependencies.png)