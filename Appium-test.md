mvn archetype:generate -DgroupId=org.testobject.example -DartifactId=appiumTest -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

Add this as a dependency to pom.xml

    <dependency>
	    <groupId>org.seleniumhq.selenium</groupId>
	    <artifactId>selenium-java</artifactId>
	    <version>2.42.2</version>
    </dependency>
    <dependency>
            <groupId>io.appium</groupId>
            <artifactId>java-client</artifactId>
            <version>1.6.2</version>
    </dependency>



