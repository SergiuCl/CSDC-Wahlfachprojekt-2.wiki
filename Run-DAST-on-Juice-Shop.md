I'll provide you with a complete Docker-based setup for running OWASP ZAP and testing it against Juice Shop.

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

## Step 7: Using ZAP API for Programmatic Control

```bash
# Start ZAP in daemon mode (if not already running)
docker run --name zap-daemon \
  --network zap-network \
  -u zap \
  -p 8080:8080 \
  -d \
  zaproxy/zap-stable \
  zap.sh -daemon -host 0.0.0.0 -port 8080 \
  -config api.disablekey=true

# Use ZAP API with curl
# Spider the target
curl "http://localhost:8080/JSON/spider/action/scan/?url=http://juice-shop:3000"

# Check spider status
curl "http://localhost:8080/JSON/spider/view/status/"

# Start active scan
curl "http://localhost:8080/JSON/ascan/action/scan/?url=http://juice-shop:3000"

# Get scan progress
curl "http://localhost:8080/JSON/ascan/view/status/"

# Get alerts
curl "http://localhost:8080/JSON/core/view/alerts/?baseurl=http://juice-shop:3000"
```

## Step 8: Analyze Results

```bash
# View HTML report
open baseline-report.html  # macOS
xdg-open baseline-report.html  # Linux
start baseline-report.html  # Windows

# Parse JSON report with jq
cat scan-report.json | jq '.site[].alerts[] | {alert: .alert, risk: .risk, url: .instances[0].uri}'

# Count vulnerabilities by risk level
cat scan-report.json | jq '.site[].alerts[].risk' | sort | uniq -c
```

## Step 9: Useful Docker Commands for Testing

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

## Step 10: Clean Up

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
  juice-shop:
    image: bkimminich/juice-shop
    ports:
      - "3000:3000"
    networks:
      - zap-network

  zap:
    image: zaproxy/zap-stable
    command: zap-webswing.sh
    ports:
      - "8080:8080"
      - "8090:8090"
    networks:
      - zap-network
    user: zap

networks:
  zap-network:
    driver: bridge
```

Run with:
```bash
# Start everything
docker-compose up -d

# Run a scan
docker-compose run --rm zap \
  zap-baseline.py -t http://juice-shop:3000 -r report.html

# Stop everything
docker-compose down
```

## Tips for Docker-based ZAP:

1. **Volume Mounts:** Always mount a local directory to persist reports
2. **Network Setup:** Use Docker networks for container-to-container communication
3. **API Mode:** Use daemon mode with API for CI/CD integration
4. **Resource Limits:** Add `--memory="2g"` for large scans
5. **Debugging:** Add `-l DEBUG` to scan commands for verbose output

This Docker-based approach is perfect for learning and will translate directly to your CI/CD pipeline in Phase 5 of your M@rs project!