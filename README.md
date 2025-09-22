# Splunk Podman Compose Setup

This repository contains a Podman Compose configuration for running Splunk Enterprise with an optional Universal Forwarder.

## Quick Start

1. **Clone or navigate to this directory**
   ```bash
   cd /home/julio/Codespace/podman/splunk
   ```

2. **Configure environment variables**
   ```bash
   # Edit the .env file to set your Splunk admin password
   cp .env .env.local  # Optional: create a local copy
   nano .env
   ```

3. **Start Splunk Enterprise**
   ```bash
   podman-compose up -d splunk
   ```

4. **Access Splunk Web Interface**
   - URL: http://localhost:8000
   - Username: `admin`
   - Password: Use the password from your `.env` file (default: `MySecurePassword123!`)

## Services

### Splunk Enterprise
- **Container**: `splunk-enterprise`
- **Image**: `splunk/splunk:latest`
- **Ports**:
  - `8000`: Splunk Web Interface
  - `8088`: HTTP Event Collector (HEC)
  - `8089`: Splunk Management Port
  - `9997`: Splunk Indexer Port
  - `1514`: Syslog (UDP/TCP)

### Splunk Universal Forwarder (Optional)
- **Container**: `splunk-forwarder`
- **Image**: `splunk/universalforwarder:latest`
- **Purpose**: Forwards logs from the local system to Splunk Enterprise

## Usage Commands

### Start Services
```bash
# Start only Splunk Enterprise
podman-compose up -d splunk

# Start Splunk Enterprise and Universal Forwarder
podman-compose --profile forwarder up -d

# Start in foreground (see logs)
podman-compose up splunk
```

### Stop Services
```bash
# Stop all services
podman-compose down

# Stop and remove volumes (WARNING: This will delete all Splunk data)
podman-compose down -v
```

### View Logs
```bash
# View Splunk logs
podman-compose logs -f splunk

# View forwarder logs
podman-compose logs -f splunk-forwarder
```

### Restart Services
```bash
# Restart Splunk
podman-compose restart splunk
```

## Configuration

### Environment Variables (.env file)

| Variable | Description | Default |
|----------|-------------|---------|
| `SPLUNK_PASSWORD` | Admin password for Splunk | `MySecurePassword123!` |
| `SPLUNK_HEC_TOKEN` | HTTP Event Collector token | (empty) |
| `TZ` | Timezone | `UTC` |

### Data Persistence

The following directories are created for data persistence:
- `data/`: Splunk data files
- `logs/`: Splunk log files
- `sample-logs/`: Sample log files for testing
- `licenses/`: Place Splunk license files here

### Volumes

- `splunk-etc`: Splunk configuration files
- `splunk-var`: Splunk variable data
- `forwarder-etc`: Universal Forwarder configuration
- `forwarder-var`: Universal Forwarder variable data

## Network Configuration

- **Network**: `splunk-network` (172.20.0.0/16)
- All services communicate through this isolated network

## Health Checks

Splunk Enterprise includes a health check that:
- Tests the web interface availability
- Runs every 30 seconds
- Has a 2-minute startup grace period

## Sample Data

A sample log file is included at `sample-logs/app.log` for testing log ingestion.

## Troubleshooting

### Common Issues

1. **Permission Denied Errors**
   ```bash
   # Fix SELinux context for volumes
   sudo setsebool -P container_manage_cgroup true
   ```

2. **Port Already in Use**
   ```bash
   # Check what's using the port
   sudo netstat -tulpn | grep :8000
   
   # Stop conflicting services or change ports in docker-compose.yml
   ```

3. **Container Won't Start**
   ```bash
   # Check container logs
   podman-compose logs splunk
   
   # Check system resources
   podman system df
   ```

### Reset Splunk Data

To completely reset Splunk (WARNING: This deletes all data):
```bash
podman-compose down -v
podman volume prune -f
podman-compose up -d
```

## Security Notes

- Change the default password in `.env` before production use
- Consider using Podman secrets for sensitive data
- Restrict network access using firewall rules
- Keep Splunk images updated regularly

## License

This setup uses Splunk's official Docker images. By running these containers, you accept Splunk's license terms:

- **Splunk General Terms**: https://www.splunk.com/en_us/legal/splunk-general-terms.html
- The configuration automatically accepts the current version of the Splunk General Terms
- For production use, ensure you have appropriate Splunk licenses
- Review and agree to the terms before using this software

## Additional Resources

- [Splunk Docker Documentation](https://splunk.github.io/docker-splunk/)
- [Podman Compose Documentation](https://docs.podman.io/en/latest/markdown/podman-compose.1.html)
- [Splunk Documentation](https://docs.splunk.com/)