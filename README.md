# SLF4J with Log4j2 - Daily Rolling File Appender

This project demonstrates how to integrate **SLF4J** with **Log4j2** and configure a **Daily Rolling File Appender** for automatic log file rotation.

## Features

- SLF4J logging API integration
- Log4j2 logging implementation
- Daily log file rollover
- Configurable log levels
- Console and file-based logging
- Easy-to-understand sample configuration

## Prerequisites

- Java 8+
- Maven or Gradle

## Dependencies

```xml
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>2.x.x</version>
</dependency>

<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-slf4j2-impl</artifactId>
    <version>2.x.x</version>
</dependency>
```

## Log4j2 Configuration

The `log4j2.xml` file configures:

- Console Appender
- Rolling File Appender
- Daily log rotation
- Log retention policy

Logs are automatically rolled over every day and archived for future reference.

## Sample Log Output

```text
2025-06-09 10:15:23 INFO  Application started successfully
2025-06-09 10:15:24 DEBUG Processing request
2025-06-09 10:15:25 ERROR Failed to process request
```



## License

This project is provided as a reference implementation for configuring SLF4J with Log4j2 using a Daily Rolling File Appender.
