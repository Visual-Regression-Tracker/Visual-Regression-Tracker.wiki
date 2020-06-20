Let’s write some tests in Java with **Selenide** and **sdk-java** library for integration with **Visual Regression Tracker**

Libraries used:
* [Selenide](https://github.com/selenide/selenide)
* [Visual Regression Tracker - sdk-java](https://github.com/Visual-Regression-Tracker/sdk-java)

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

### Configure Visual Regression Tracker and add image assertion
Open `GoogleSearchTest.java` and add configuration to establish connection with service
```
Config config = new Config(
    // apiUrl - URL to Visual Regression Tracker backend
    "http://localhost:4200",
    
    // projectId - copy from project details 
    "003f5fcf-6c5f-4f1f-a99f-82a697711382",
    
    // apiKey - copy from user details
    "F5Z2H0H2SNMXZVHX0EA4YQM1MGDD",
    
    // branch - helps to identify version of application under test
    "develop"
);
```
Create instance of `VisualRegressionTracker` class with created config
```
@Before
public void setUp() {
    vrt = new VisualRegressionTracker(config);
}
```
Add assertion at the end of existing test
```
String imageBase64 = ((TakesScreenshot) WebDriverRunner.getWebDriver()).getScreenshotAs(OutputType.BASE64);
vrt.track("Search result page", imageBase64);
```
![init test](https://github.com/Visual-Regression-Tracker/Visual-Regression-Tracker/blob/master/public/selenide_tutorial/init_test.png)