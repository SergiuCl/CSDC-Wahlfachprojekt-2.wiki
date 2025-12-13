# Prerequisites
- Groovy installed
- Maven installed and environment variables set for windows
- Groovy, docker compose and automation plans available in the branch `run-dast-on-benchmark-app`

# Build the benchmark
- Go to `https://owasp.org/www-project-benchmark/` and follow the instructions on how to build the app. In this project it is done using Java and Maven. Check `Java Quick Start` tab

### Getting, Building, and Running the Benchmark for Java
To download and build everything:
```
$ git clone https://github.com/OWASP-Benchmark/BenchmarkJava
$ cd BenchmarkJava
$ mvn compile   (This compiles it)
$ .\runRemoteAccessibleBenchmark.bat - This compiles and runs it.
```

### After starting the app you can access it on https://127.0.0.1:8443/benchmark/

# Run DAST
- Start one of the scans, e.g. `groovy runZapAF.groovy baseline https://host.docker.internal:8443/benchmark`
