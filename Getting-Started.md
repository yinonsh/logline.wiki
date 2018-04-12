Only 2 steps and you're ready to go !

### Get the code

Fork the repository, and then either import the maven project into your favorite IDE, or simply run 'mvn install' to create the jar artifact.

### Configure logging framework 

By adding the logline appender to the ROOT logger (or other preferred logger). Supported frameworks are Logback and Log4j2.

#### Example Logback configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true">
    <appender name="Console" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%date [%level] [%thread] [%file:%line] %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="Logline" class="org.logline.logback.LogbackLogLineAppender"/>
	
    <root level="info">
        <appender-ref ref="Console" />
        <appender-ref ref="Logline" />
    </root>
</configuration>
```

#### Example Log4j2 configuration:

```xml

<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="warn" strict="true" name="XMLConfigTest"
	packages="org.logline.log4j">
	<Appenders>
		<Appender type="Console" name="STDOUT">
			<Layout type="PatternLayout" pattern="%m %n" />
		</Appender>
		<Appender type="Log4jLogLineAppender" name="logline" />
	</Appenders>
	<Loggers>
		<Root level="info">
			<AppenderRef ref="STDOUT" />
			<AppenderRef ref="logline" />
		</Root>
	</Loggers>
</Configuration>
```