OWASP Juice shop: https://github.com/juice-shop/juice-shop

## Step 1: Set Up Juice Shop with Docker

```bash
# Pull and run Juice Shop
docker pull bkimminich/juice-shop
docker run --name juice-shop -d -p 3000:3000 bkimminich/juice-shop

# Verify it's running
curl http://localhost:3000
# Or open browser: http://localhost:3000
```

## Step 2: Run OWASP ZAP with Docker

### Option A: ZAP with Web UI (Webswing)
`Choose option A for the first phase of the project, it is easier to understand what is happening using the Web UI`
```bash
# Pull ZAP Docker image
docker pull zaproxy/zap-stable

# Run ZAP with web-based UI
docker run --name zap \
  -u zap \
  -p 8080:8080 \
  -p 8090:8090 \
  -d \
  zaproxy/zap-stable \
  zap-webswing.sh

# Access ZAP UI at: http://localhost:8080/zap/
# Default: No authentication required for local access
```
#### Explanation
```
docker run                    # Main Docker command to create and run a new container

--name zap                    # Names the container "zap" so you can easily reference it later
                             # Without this, Docker generates a random name like "amazing_einstein"
                             # Allows you to use: docker stop zap, docker start zap, etc.

-u zap                       # Run the container as the 'zap' user (not root)
                            # This is a security best practice - ZAP image has a built-in 'zap' user
                            # Prevents potential security issues from running as root

-p 8080:8080                # Port mapping: [host-port]:[container-port]
                           # Maps port 8080 on your computer to port 8080 inside the container
                           # This is where the ZAP Web UI (Webswing) will be accessible
                           # You'll access ZAP at: http://localhost:8080/zap/

-p 8090:8090               # Second port mapping
                          # Maps port 8090 for ZAP's API and proxy functionality
                          # Used for API calls and when using ZAP as a proxy for your browser

-d                         # Run in "detached" mode (in the background)
                          # Container runs in background, freeing up your terminal
                          # Without -d, the terminal would be blocked showing ZAP logs

zaproxy/zap-stable        # The Docker image to use
                         # zaproxy = Docker Hub organization
                         # zap-stable = image name and tag (stable version)
                         # Could also use zap-weekly for latest features or zap-bare for minimal

zap-webswing.sh          # The command to run inside the container
                        # This script starts ZAP with Webswing (web-based UI)
                        # Alternative commands:
                        #   - zap.sh: starts regular ZAP
                        #   - zap.sh -daemon: starts in headless mode
                        #   - zap-baseline.py: runs baseline scan
                        #   - zap-full-scan.py: runs full scan
```

### Option B: Headless ZAP with API (for automation)
```bash
# Run ZAP in daemon mode with API enabled
docker run --name zap \
  -u zap \
  -p 8080:8080 \
  -d \
  zaproxy/zap-stable \
  zap.sh -daemon -host 0.0.0.0 -port 8080 \
  -config api.addrs.addr.name=.* \
  -config api.addrs.addr.regex=true \
  -config api.disablekey=true
```

## Step 3: Create Docker Network (for container communication)

```bash
# Create a network so containers can communicate
docker network create zap-network

# Connect both containers to the network
docker network connect zap-network juice-shop
docker network connect zap-network zap

# Now ZAP can reach Juice Shop via: http://juice-shop:3000
```
### Info
A Docker network creates a **virtual network bridge** that allows containers to communicate
Once both containers are on the same network:
1. **Containers can find each other by name** (Docker provides automatic DNS)
2. **Direct container-to-container communication** (no need to go through host)
3. **Use container names as hostnames**

## Step 4: Run Your First Scans

### Quick Baseline Scan (Passive scan only)
```bash
# Run a baseline scan (quick, non-intrusive)
docker run --rm \
  --network zap-network \
  -v $(pwd):/zap/wrk:rw \
  -t zaproxy/zap-stable \
  zap-baseline.py \
  -t http://juice-shop:3000 \
  -r baseline-report.html

# COMMAND I USED IN WINDOWS TERMINAL
docker run --rm --network zap-network -v "%cd%:/zap/wrk:rw" -t zaproxy/zap-stable zap-baseline.py -t http://juice-shop:3000 -r baseline-report.html
```
#### Parameters Explained:
```
docker run                    # Create and run a new container

--rm                         # AUTOMATICALLY REMOVE container after it exits
                            # Without this, stopped containers accumulate and take up space
                            # Good for one-time scan jobs - clean up after yourself
                            # Compare: without --rm, you'd need to manually docker rm [container]

--network zap-network       # ATTACH container to the 'zap-network' we created earlier
                           # This allows the container to reach juice-shop by name
                           # Without this, container can't resolve http://juice-shop:3000

-v $(pwd):/zap/wrk:rw      # VOLUME MOUNT - Critical for getting reports out!
                           # $(pwd) = your current directory on host machine
                           # :/zap/wrk = maps to /zap/wrk directory inside container
                           # :rw = read/write permissions
                           # This is WHERE YOUR REPORT WILL BE SAVED
                           # Windows PowerShell: use ${PWD} instead of $(pwd)
                           # Windows CMD: use %cd% instead of $(pwd)

-t                          # ALLOCATE A PSEUDO-TTY (terminal)
                           # Shows colored output and progress indicators
                           # Makes the output more readable in your terminal
                           # Without -t: plain text output, no colors

zaproxy/zap-stable         # The Docker image to use
                          # Official ZAP stable release image

zap-baseline.py            # THE SCRIPT being run inside the container
                          # baseline.py = passive scanning only (safe, non-intrusive)
                          # Alternatives:
                          #   - zap-full-scan.py (active attacks - dangerous for production)
                          #   - zap-api-scan.py (for API testing with OpenAPI/Swagger)
                          # Baseline scan ONLY reports what it observes, doesn't attack

-t http://juice-shop:3000  # TARGET URL to scan
                          # -t = target flag
                          # juice-shop = container name (resolved via Docker network)
                          # :3000 = port where Juice Shop is running
                          # Could also use: http://host.docker.internal:3000 without network

-r baseline-report.html    # REPORT output file
                          # -r = report flag
                          # Creates an HTML report named 'baseline-report.html'
                          # Saved in current directory (thanks to volume mount)
                          # Other formats: -x report.xml, -J report.json, -w report.md
```

### Full Active Scan (Comprehensive)
```bash
# Run a full scan (takes longer, actively attacks)
docker run --rm \
  --network zap-network \
  -v $(pwd):/zap/wrk:rw \
  -t zaproxy/zap-stable \
  zap-full-scan.py \
  -t http://juice-shop:3000 \
  -r full-scan-report.html \
  -l WARN

# Windows command
docker run --rm --network zap-network -v "%cd%:/zap/wrk:rw" -t zaproxy/zap-stable zap-full-scan.py -t http://juice-shop:3000 -r full-scan-report.html -l WARN
```
Params explained:
```
zap-full-scan.py           # The ZAP script being executed
                          # full-scan = Active scanning (attacks the target)
                          # Alternatives: zap-baseline.py (passive only)
                          #              zap-api-scan.py (for API testing)

-t http://juice-shop:3000  # TARGET to scan
                          # -t = target flag
                          # The URL that ZAP will scan

-r full-scan-report.html   # REPORT output
                          # -r = report flag (HTML format)
                          # Creates an HTML file with scan results

-l WARN                    # LOG LEVEL
                          # -l = log level flag
                          # WARN = only show warnings and errors
                          # Options: DEBUG, INFO, WARN, ERROR

# Additional Common Parameters:
-w report.md              # Markdown report output
-J report.json            # JSON report output  
-x report.xml             # XML report output
-m 10                     # Max scan time in minutes
-d                        # Show debug messages
-j                        # Use AJAX spider (for JavaScript apps)
-c config.conf            # Use custom config file
-I "regex"                # Include URLs matching regex
-X "regex"                # Exclude URLs matching regex
-z "ZAP options"          # Pass additional ZAP configurations
```

### Scan with More Control
```bash
# Run with more options
docker run --rm \
  --network zap-network \
  -v $(pwd):/zap/wrk:rw \
  -t zaproxy/zap-stable \
  zap-full-scan.py \
  -t http://juice-shop:3000 \
  -r scan-report.html \
  -w scan-report.md \
  -J scan-report.json \
  -m 10 \
  -z "-config scanner.maxScanDurationInMins=30"

# Windows command
docker run --rm --network zap-network -v "%cd%:/zap/wrk:rw" -t zaproxy/zap-stable zap-full-scan.py -t http://juice-shop:3000 -r scan-report.html -w scan-report.md -J scan-report.json -m 10 -z "-config scanner.maxScanDurationInMins=30"
```

Options explained:
- `-r`: HTML report
- `-w`: Markdown report  
- `-J`: JSON report
- `-m`: Maximum time in minutes
- `-z`: Pass additional ZAP options

## Step 5: Using ZAP with Web UI (Recommended for Learning)

If you started ZAP with webswing (Option A in Step 2):

1. **Access ZAP UI:**
   - Open browser: http://localhost:8080/zap/
   - You'll see the ZAP desktop interface in your browser

2. **Manual Scan via UI:**
   - Click "Automated Scan" button
   - Enter URL: `http://juice-shop:3000` (if using docker network)
   - Or: `http://host.docker.internal:3000` (if not using network)
   - Click "Attack"

3. **Configure Spider and Scanner:**
   - Go to Tools → Options → Spider
   - Set max depth and max children
   - Go to Tools → Options → Active Scan
   - Configure attack strength

## Step 6: Advanced Scanning with Authentication

Create a script file for authenticated scanning:

```bash
# Create a file: juice-shop-auth-scan.sh
cat > juice-shop-auth-scan.sh << 'EOF'
#!/bin/bash

# Register a user first (using Juice Shop API)
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"testpass123"}'

# Run ZAP with authentication
docker run --rm \
  --network zap-network \
  -v $(pwd):/zap/wrk:rw \
  -t zaproxy/zap-stable \
  zap-full-scan.py \
  -t http://juice-shop:3000 \
  -r auth-scan-report.html \
  -z "-config formhandler.fields.field(0).fieldId=email \
       -config formhandler.fields.field(0).value=test@test.com \
       -config formhandler.fields.field(0).enabled=true \
       -config formhandler.fields.field(1).fieldId=password \
       -config formhandler.fields.field(1).value=testpass123 \
       -config formhandler.fields.field(1).enabled=true"
EOF

chmod +x juice-shop-auth-scan.sh
./juice-shop-auth-scan.sh
```


## Useful Docker Commands for Testing

```bash
# Quick scan variations
# Ajax Spider scan (good for modern apps)
docker run --rm \
  --network zap-network \
  -v $(pwd):/zap/wrk:rw \
  -t zaproxy/zap-stable \
  zap-full-scan.py \
  -t http://juice-shop:3000 \
  -j \
  -r ajax-scan-report.html

# Scan specific paths
docker run --rm \
  --network zap-network \
  -v $(pwd):/zap/wrk:rw \
  -t zaproxy/zap-stable \
  zap-baseline.py \
  -t http://juice-shop:3000 \
  -c path-config.conf \
  -I "^http://juice-shop:3000/api/.*"

# Generate different report formats
docker run --rm \
  --network zap-network \
  -v $(pwd):/zap/wrk:rw \
  -t zaproxy/zap-stable \
  zap-full-scan.py \
  -t http://juice-shop:3000 \
  -x report.xml \
  -r report.html \
  -w report.md \
  -J report.json
```

## Clean Up

```bash
# Stop and remove containers
docker stop juice-shop zap zap-daemon
docker rm juice-shop zap zap-daemon

# Remove network
docker network rm zap-network

# Remove images (optional)
docker rmi zaproxy/zap-stable bkimminich/juice-shop
```

## Docker Compose Alternative (All-in-One)

Create a `docker-compose.yml` for easier management:

```yaml
version: '3'

services:
  # Target application to be scanned
  juice-shop:
    image: bkimminich/juice-shop
    ports:
      - "3000:3000"              # Expose Juice Shop on localhost:3000
    networks:
      - zap-network               # Connect to shared network (added this for consistency)

  # ZAP with Web UI for manual testing and learning
  zap-ui:
    image: zaproxy/zap-stable
    command: zap-webswing.sh      # Start ZAP with web-based GUI
    ports:
      - "8080:8080"              # Access ZAP UI at http://localhost:8080/zap/
    networks:
      - zap-network              # Connect to shared network for container communication

  # Baseline scan service - passive scanning only (safe, fast)
  baseline-scan:
    image: zaproxy/zap-stable
    volumes:
      - ./reports:/zap/wrk:rw    # Mount local ./reports folder to save scan results
                                 # Creates 'reports' folder in current directory if not exists
    command: zap-baseline.py -t http://juice-shop:3000 -r baseline-report.html
    #        ^ Script to run    ^ Target URL using container name   ^ Output file
    profiles:
      - scan                     # Only runs when --profile scan is specified
                                # Prevents automatic start with docker-compose up
    networks:
      - zap-network             # Same network to reach juice-shop by name

  # Full scan service - active attacks (finds real vulnerabilities)
  full-scan:
    image: zaproxy/zap-stable
    volumes:
      - ./reports:/zap/wrk:rw   # Same volume mount for reports
    command: zap-full-scan.py -t http://juice-shop:3000 -r full-scan-report.html -m 10
    #        ^ Active scanner    ^ Target               ^ Report name        ^ Max 10 min timeout
    profiles:
      - scan                    # Only runs with --profile scan flag
    networks:
      - zap-network

  # Optional: Add API scan service for Phase 2 of your project
  api-scan:
    image: zaproxy/zap-stable
    volumes:
      - ./reports:/zap/wrk:rw
    command: zap-api-scan.py -t http://juice-shop:3000/api-docs -f openapi -r api-scan-report.html
    #        ^ API scanner      ^ OpenAPI/Swagger URL        ^ Format  ^ Report
    profiles:
      - scan
    networks:
      - zap-network

networks:
  zap-network:
    driver: bridge              # Standard Docker network driver
                               # Allows containers to communicate using service names
```

Run with:
```bash
# Start everything
docker-compose up -d

# Access services:
#    - Juice Shop: http://localhost:3000
#    - ZAP UI: http://localhost:8080/zap/

# Baseline scan
docker-compose --profile scan run --rm baseline-scan

# Full scan (10+ minutes)
docker-compose --profile scan run --rm full-scan

# API scan (when you have OpenAPI docs)
docker-compose --profile scan run --rm api-scan

# Stop everything
docker-compose down

# Clean up everything (including network and volumes)
docker-compose down -v

```

## Tips for Docker-based ZAP:

1. **Volume Mounts:** Always mount a local directory to persist reports
2. **Network Setup:** Use Docker networks for container-to-container communication
3. **API Mode:** Use daemon mode with API for CI/CD integration
4. **Resource Limits:** Add `--memory="2g"` for large scans
5. **Debugging:** Add `-l DEBUG` to scan commands for verbose output

This Docker-based approach is perfect for learning and will translate directly to your CI/CD pipeline in Phase 5 of your M@rs project!