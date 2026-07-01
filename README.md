# Tomcat & Nginx Log Analyzer & Enterprise Operations Toolkit

An enterprise-ready portfolio and study project designed for **Middle Java Developers** to demonstrate deep mastery of the **Linux / Nginx / Apache Tomcat** ecosystem.

---

## 🎯 What This Toolkit Demonstrates (Interview Key Points)

1. **Advanced Java & Regular Expressions**:
   - Compiling static `Pattern` objects for high-throughput regex parsing of Nginx and Tomcat log formats.
   - Resource-safe streaming of multi-gigabyte log files using `BufferedReader` and `try-with-resources`.
   - Comprehensive statistical aggregation (HTTP 200 OK vs. HTTP 500 Internal Server Errors, endpoint failure distributions).
2. **Linux DevOps Automation & Shell Scripting**:
   - Production-grade Bash scripting (`set -euo pipefail`, array handling, safe evaluation).
   - Log rotation, archiving (`tar.gz`), and retention enforcement without locking active Tomcat file descriptors.
   - Cron job scheduling for automated midnight maintenance.
3. **Nginx Reverse Proxy Architecture**:
   - Offloading SSL/TLS termination and static content delivery from Tomcat's JVM threads.
   - Critical header forwarding (`X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`) and corresponding Tomcat `RemoteIpValve` integration.
   - Timeouts, proxy buffering, and WebSocket upgrade handling.

---

## 📁 Project Structure

```text
├── src/com/loganalyzer/
│   └── LogAnalyzer.java         # Standalone Java utility for parsing and analyzing logs
├── scripts/
│   └── rotate_tomcat_logs.sh    # Production Linux Bash script for log archiving & cron setup
├── config/
│   └── nginx_reverse_proxy.conf # Annotated Nginx reverse proxy configuration for Tomcat
├── sample_logs/
│   ├── nginx_access.log         # Sample Nginx access log with varied HTTP status codes
│   ├── tomcat_access.log        # Sample Tomcat access log
│   └── catalina.out             # Sample Tomcat application/console log with exceptions
└── bin/                         # Compiled Java bytecode (generated upon compilation)
```

---

## 🚀 Quickstart: Running the Java Log Analyzer

### Step 1: Compile the Java Application
From the root directory of this project:
```powershell
mkdir -Force bin
javac -d bin src/com/loganalyzer/LogAnalyzer.java
```

### Step 2: Run the Analyzer
You can run it against the included sample logs:
```powershell
java -cp bin com.loganalyzer.LogAnalyzer
```

Or pass specific custom log file paths:
```powershell
java -cp bin com.loganalyzer.LogAnalyzer sample_logs/nginx_access.log /path/to/another/logfile.log
```

---

## 🔬 How to Study This Code for an Interview

Every file in this project is **heavily commented** with architectural notes and rationale. When discussing this project or answering technical questions during an interview, emphasize the following points:

### 1. Why compile Regex patterns statically in Java?
> *"In our `LogAnalyzer`, I declared the regex patterns as `private static final Pattern`. If we compiled the regex inside the `while(reader.readLine())` loop, Java would re-evaluate and recompile the state machine on every single line. In a production log file with 10 million lines, static compilation reduces CPU overhead by over 80%."*

### 2. Why use `BufferedReader` instead of `Files.readAllLines()`?
> *"In a Linux environment, logs can easily exceed several gigabytes. `Files.readAllLines()` loads the entire file into the JVM heap, which will trigger an `OutOfMemoryError` or severe garbage collection pauses. Using `BufferedReader` streams the file line-by-line with a tiny 8KB buffer footprint."*

### 3. Why does the Bash rotation script use `-mtime +0` when finding logs?
> *"When Tomcat is running, the JVM holds open file descriptors to active logs like today's `catalina.out` or `catalina.2026-07-01.log`. If a cron job compresses or removes an actively opened file, it can cause disk space leaks or write exceptions in Java. Using `-mtime +0` ensures we only archive logs modified at least 24 hours ago."*

### 4. Why do we need `proxy_set_header X-Forwarded-For` in Nginx and `RemoteIpValve` in Tomcat?
> *"When Nginx acts as a reverse proxy, Tomcat sees all traffic coming from `127.0.0.1`. If our Spring Boot app calls `request.getRemoteAddr()` for rate limiting, auditing, or geolocation, it would break without forwarding headers. By setting `X-Forwarded-For` in Nginx and enabling `RemoteIpValve` in Tomcat's `server.xml`, Tomcat automatically intercepts the header and injects the true client IP into the Servlet Request."*
