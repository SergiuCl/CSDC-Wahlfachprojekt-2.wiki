# Run scans

## Run different types of scans: Baseline scan (passive, safe, fast):
```yaml
docker-compose -f docker-compose-mars-scan.yml --profile scan run --rm baseline-scan
```

### Params explained:
**docker-compose** - Docker Compose command-line tool <br>
**-f docker-compose-mars-scan.yml** - File - Specify which compose file to use <br>
**--profile scan** - Profile - Only start services tagged with "scan" profile <br>
**run**- Run a one-time command in a service (vs up for persistent services) <br>
**--rm** - Remove - Delete the container when it finishes <br>
**baseline-scan** - The name of the service to run (from your YAML file) <br>


## ZAP UI for manual exploration
```yaml
docker-compose -f docker-compose-mars-scan.yml up zap-ui
```

### If you want to test the application using ZAP UI use the following URL
```yaml
http://host.docker.internal:8082/marsDemo
```


## Test connectivity to m@rs app
### Start an interactive container to manually test
```yaml
docker run --rm -it --add-host host.docker.internal:host-gateway alpine sh
```
**OR**
### Use the connectivity test from docker compose
```yaml
docker-compose -f docker-compose-mars-scan.yml --profile test run --rm connectivity-test
```

## Run scan with connectivity test (Test first, then scan only if test passes)
```yaml
docker-compose -f docker-compose-mars-scan.yml --profile test run --rm connectivity-test && docker-compose -f docker-compose-mars-scan.yml --profile scan run --rm baseline-scan
```

# Other commands
### Run a container with extra_hosts - you can then type in the terminal e.g. `cat /etc/hosts` for checking the DNS mapping or `ping host.docker.internal`
```yaml
docker run --rm -it --add-host host.docker.internal:host-gateway alpine sh

docker run - Creates and starts a new container
--rm - Remove - Automatically delete the container when it stops
-i - Interactive - Keep STDIN open (allows you to type)
-t - TTY - Allocate a pseudo-terminal (gives you a proper shell)
--add-host - Add custom hostname mapping to /etc/hosts inside container
host.docker.internal:host- Map hostname host.docker.internal to your host machine's IP
alpine - The Docker image to use (lightweight Linux distribution)
sh - The command to run inside the container (starts a shell)
```

## Run owasp zap with automation framework
```yaml
docker compose -f docker-compose-mars-scan.yml --profile af run --rm zap-af
```
## Run owasp zap with automation framework using the groovy script
```yaml
# mode can be e.g. baseline, full or api
groovy runZapAF.groovy <MODE> 
```

