# Prerequisites
- Groovy installed
- Maven installed and environment variables set for windows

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
## Docker compose
```yaml
services:
  zap-af:
    image: zaproxy/zap-stable
    volumes:
      - ./reports:/zap/wrk/reports:rw
      - ./zap-plans:/zap/wrk/zap-plans:rw
      - ./api-specs:/zap/wrk/api-specs:ro
    entrypoint: /bin/bash
    command: >
      -c "
       test -n \"$$PLAN_FILE\" && /zap/zap.sh -cmd -autorun \"$$PLAN_FILE\" || { echo 'PLAN_FILE not set'; exit 2; }
       "
    environment:
      - JAVA_OPTS=-Xmx2048m
    profiles:
      - af
    networks:
      - zap-network
    extra_hosts:
      - "host.docker.internal:host-gateway"

networks:
  zap-network:
    driver: bridge

```
- Start one of the scans, e.g. `groovy runZapAF.groovy baseline https://host.docker.internal:8443/benchmark`
