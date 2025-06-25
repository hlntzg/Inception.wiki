
##  1. Preliminary Setup

###  Check Before Starting
- Git repo contains:
  - `Makefile` at root
  - `srcs/` directory
  - `.env` file
- Run cleanup (as required by the evaluation sheet):

```bash
docker stop $(docker ps -qa)
docker rm $(docker ps -qa)
docker rmi -f $(docker images -qa)
docker volume rm $(docker volume ls -q)
docker network rm $(docker network ls -q) 2>/dev/null
```

---

##  2. Project Setup

###  Build and Launch
```bash
make
# or for full output:
cd srcs
docker-compose up --build
```

---

##  3. Containers & Volumes

###  Check Running Containers
```bash
docker ps
docker-compose -f srcs/docker-compose.yml ps
```

###  Inspect Volumes
```bash
docker volume ls
docker volume inspect <volume_name>
# Path must include /home/<login>/data/
```

###  Check Entrypoint Process (PID 1) - correct usage of Docker daemon:
```bash
docker exec -it <container_name> ps aux
# PID 1 must NOT be bash, sh, sleep, tail -f, etc.
```
What should be checked:
Verifying that PID 1 inside each container is the main service process, not just a placeholder like bash, sh, sleep, or tail -f. This ensures:
- The container is running as designed.
- Docker’s signal handling (e.g. for shutdown) works correctly.
- It aligns with production-grade containerization practices.

---

##  4. Docker Network

###  Verify Custom Network
```bash
docker network ls
```
```bash
NETWORK ID     NAME        DRIVER    SCOPE
acfd2322adcf   bridge      bridge    local
3f609e8f9f47   host        host      local
c849982a6bba   inception   bridge    local
0d6086677eba   none        null      local
```
- The inception network exists.
- It is listed, so it is visible.
- It uses the bridge driver, which is common for custom networks.
```bash
docker network inspect <network_name>
```
- "Name": "inception" → It's a named, non-default network (so custom).
- "Driver": "bridge" → Typical for user-defined networks (not the default bridge).
- "Containers" includes your nginx, mariadb, and wordpress → They're all attached to this network.
- "Subnet": "172.18.0.0/16" → Docker assigned a subnet to it, separate from the default.
- "com.docker.compose.network": "inception" → Indicates it was created via Docker Compose.

---

##  5. NGINX + TLS

###  NGINX Running & Secure
```bash
docker-compose ps nginx
docker exec -it nginx netstat -tlnp
docker inspect nginx | grep '"HostPort": "443"'
```

###  Test TLS Access
```bash
curl -k http://<login>.42.fr       # should FAIL
curl -k https://<login>.42.fr      # should return HTML
curl -v https://<login>.42.fr      # shows TLS version info
# Optionally:
openssl s_client -connect <login>.42.fr:443
```

---

##  6. WordPress

###  WordPress Setup
- No setup screen visible
- Admin login works (`admin` must not be in username)
- Add comment and edit a page (confirm it's updated)

###  Check Services
```bash
docker exec -it wordpress ps aux | grep php-fpm
```

###  DB Connectivity from WordPress
```bash
docker exec -it wordpress sh
mysql -h mariadb -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"
```

---

##  7. MariaDB

###  Access MariaDB
```bash
docker exec -it mariadb sh
mysql -u root -p   # blank password must fail!
```

###  SQL Checks
```sql
SHOW DATABASES;
USE wordpress;
SHOW TABLES;
SELECT * FROM wp_users;
SELECT User, Host FROM mysql.user;
SHOW GRANTS FOR '<user>'@'%';
```

---

##  8. Persistence Test

- Add comment or edit page
- Reboot VM
- Run:
```bash
make
```
- Revisit site and confirm changes are still there

---

##  9. Important concepts

###  Docker vs Virtual Machine
- Docker uses OS-level virtualization, sharing the host kernel. Lighter, faster, and more resource-efficient than full VMs, which emulate hardware and run full guest OS.

###  How Docker Compose Works
- `docker-compose.yml` defines services, volumes, networks. Docker Compose automates container build, configuration, and startup as a multi-container application.

###  Image vs Container
- **Image** = static template (snapshot of a filesystem + config)
- **Container** = running instance of an image

###  Docker Network and Volume Purpose
- **Network**: allows isolated containers to communicate.
- **Volume**: stores persistent data outside container lifecycle (e.g., database files, uploads).

###  Project Structure Rationale
- Each service in its own directory
- Separation of concerns with `conf/` for config and `tools/` for scripts
- Ensures modularity, maintainability, and subject compliance

---
