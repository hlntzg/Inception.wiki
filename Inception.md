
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
```
```bash
docker exec -it nginx netstat -tlnp
```
```bash
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      
tcp        0      0 127.0.0.11:41851        0.0.0.0:*               LISTEN      
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      
tcp        0      0 :::443                  :::*                    LISTEN      
udp        0      0 127.0.0.11:60791        0.0.0.0:*           
```
- NGINX container is listening on port 80 inside the container.
- Port 80 is not exposed to the host, so can't be access from outside.
- From `docker compose ps`: No mapping for port 80, only 443 (HTTPS) is exposed!
``` bash
docker inspect nginx | grep '"HostPort": "443"'
```
This is used to check whether port 443 is mapped from the container to the host.
- `docker inspect nginx`: Shows detailed JSON info about the nginx container.
- `grep '"HostPort": "443"'`: Filters out the part showing that port 443 is published to the host.

```bash
docker inspect nginx | grep '"HostPort": "80"'
```
[!] If you don’t get any output, that means port 80 is NOT mapped.

###  Test TLS Access
```bash
curl -k http://<login>.42.fr       # should FAIL
curl -k https://<login>.42.fr      # should return HTML
curl -v https://<login>.42.fr      # shows TLS version info
```
- DNS works: hutzig.42.fr resolves to 127.0.0.1
- Connection works: curl connects to port 443
- TLS works: Handshake completes
- SSL error: `SSL certificate problem: self-signed certificate`. This is expected because we're using a self-signed SSL certificate, not one trusted by default system Certificate Authorities (CAs).

Optionally:
```bash
openssl s_client -connect <login>.42.fr:443
```
- Shows valid certificate format and TLS setup.
- `verify error:num=18:self-signed certificate`:  normal for self-signed certs.
- The certificate subject/issuer is: `CN=hutzig.42.fr`
So everything on the NGINX + TLS side is functioning — the error is only about trust, not connection or configuration.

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

```bash
    1 root      0:00 {php-fpm83} php-fpm: master process (/etc/php83/php-fpm.co
    9 www-data  0:00 {php-fpm83} php-fpm: pool www
   10 www-data  0:00 {php-fpm83} php-fpm: pool www

```
This confirms that PHP-FPM is running correctly in your WordPress container:
- `php-fpm`: master process is active (PID 1)
- Worker processes (php-fpm: pool www) are running under www-data

###  DB Connectivity from WordPress
```bash
docker exec -it wordpress sh
mariadb -h mariadb -u"$DB_USER" -p"$DB_USER_PWD" "$DB_NAME"
```

###  Check for DB settings from WordPress container:
```bash
docker exec -it wordpress sh
cat wp-config.php | grep DB_
```
```bash
/var/www/html # cat wp-config.php | grep DB_
define( 'DB_NAME', 'dbwordpress' );
define( 'DB_USER', 'dbuser' );
define( 'DB_PASSWORD', 'dbuserpassword' );
define( 'DB_HOST', 'mariadb' );
define( 'DB_CHARSET', 'utf8' );
define( 'DB_COLLATE', '' );
```

```bash
/var/www/html # mariadb -h mariadb -u"$DB_USER" -p"$DB_USER_PWD" "$DB_NAME"
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 7
Server version: 11.4.5-MariaDB-log Alpine Linux

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [dbwordpress]> 
```
This means that WordPress container has successfully connected to the MariaDB container using the correct:
- `Host`: mariadb (Docker service name)
- `User`: $DB_USER (i.e., dbuser)
- `Password`: $DB_USER_PWD (i.e., dbuserpassword)
- `Database`: $DB_NAME (i.e., dbwordpress)

This confirms:
- Networking is correctly configured in Docker (your containers can talk to each other).
- The database exists (dbwordpress).
- The user has privileges on it.
- The credentials from .env are properly used inside the WordPress container.

---

##  7. MariaDB

###  Access MariaDB
```bash
docker exec -it mariadb sh
mariadb -u root -p   # blank password must fail!
```

```bash
mariadb -u dbuser -p$DB_USER_PWD -h127.0.0.1
mariadb -u dbroot -p$DB_ROOT_PWD -h127.0.0.1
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

###  Docker
Docker is a _tool_ for building, deploying, and running applications consistently across different systems using containers—lightweight, isolated environments that package all necessary code and dependencies to ensure uniform behavior across machines.

###  Docker Compose
- Docker lets you package an app and its dependencies into a container, so it runs the same anywhere. You create a `Dockerfile`, build an image, and run it as a container. `Docker Compose` helps when you need multiple containers (e.g., a web app + a database).
- `docker-compose.yml` defines services, volumes, networks. Docker Compose automates container build, configuration, and startup as a multi-container application.

#### A Docker Compose has 3 important parts, which are:
- Services: Define and run containers. Each service has a name, image, environment variables, and exposed ports. Running `docker-compose up` creates a container for each service.
- Networks: Enable communication between containers. Containers on the same network can reach each other by name, without needing IP addresses.
- Volumes: Provide shared, persistent storage between containers. Containers can access the same volume to share data without manual copying.

Here's an example of a Docker Compose:
```bash
version: '3'

# All the services that you will work with should be declared under the SERVICES section!
services:

  # Name of the first service (for example nginx)
  nginx:
  
    # The hostname of the service (will be the same as the service name!)
    hostname: nginx
    
    # Where the service exists (path) so you can build it
    build:
      context: ./requirements/nginx
      dockerfile: Dockerfile
      
    # Restart to always keep the service restarting in case of any unexpected errors causing it to go down
    restart: always
    
    # This line explains itself!!!
    depends_on:
      - wordpress
      
    # The ports that will be exposed and you will work with
    ports:
      - 443:443
      
    # The volumes that you will be mounted when the container gets built
    volumes:
      - wordpress:/var/www/html
      
    # The networks that the container will connect and communicate with the other containers
    networks:
      - web
```

#### Docker and Docker Compose are useful for several reasons:
- Consistency: Apps run the same across all environments, eliminating "it works on my machine" issues.
- Isolation: Containers run independently, preventing conflicts between apps or versions.
- Efficiency: Lightweight and faster than virtual machines, enabling better resource usage (run more applications on the same hardware).
- Easy Setup: Define complex setups in code (`Dockerfile`, `docker-compose.yml`) for quick deployment.
- Portability: Containers can run anywhere, making them ideal for local, cloud, etc.
- Scaling: Easily run and scale multiple services using Docker Compose by running more containers of the same type.
- Version Control: Lock in specific tool and library versions for reliable, reproducible builds.

###  Image vs Container
- **Image** = static template (snapshot of a filesystem + config)
- **Container** = running instance of an image
- _Docker image without Docker Compose_: It’s a standalone image meant to run a single container. You run it with the `docker run` command, specifying ports, volumes, and other settings manually.
- _Docker image with Docker Compose_: It’s part of a setup described in a `docker-compose.yml` file, where multiple services (containers) are defined. In Docker Compose there is no need to manually configure and run each container individually.

###  Docker vs Virtual Machine
Containers and Virtual machines have similar resource isolation and allocation benefits but function differently because containers virtualize the operating system instead of the hardware. __Containers are more portable and efficient__.

| **Aspect**              | **Docker (Containers)**                                                                 | **Virtual Machines (VMs)**                                                        |
|------------------------|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| **Virtualization Type** | OS-level virtualization, sharing host OS kernel                                        | Hardware-level virtualization, with each VM running its own full guest OS         |
| **Resource Efficiency** | Lightweight, lower overhead, shares host resources                                     | Higher overhead, each VM requires its own OS and resources                        |
| **Startup Time**        | Starts in seconds (or less), no OS boot required                                       | Slower startup due to OS boot time                                                |
| **Portability**         | Highly portable across environments (dev, test, prod)                                  | Less portable due to OS and hardware dependencies                                 |
| **Consistency**         | Same environment across all stages, eliminating "works on my machine" issues           | More variation between environments; greater risk of inconsistency                |
| **Scalability**         | Easy to scale up/down rapidly (ideal for microservices and cloud-native workloads)     | Slower to scale; resource-intensive                                               |
| **Disk Footprint**      | Smaller size; shares OS and layers between containers                                  | Larger size; each VM needs a full OS image                                        |
| **Maintenance**         | Easier to update/replace containers without affecting the system                       | More complex updates; entire VMs may need patching or rebooting                   |


###  Docker Network and Volume Purpose
- **Network**: allows isolated containers to communicate.
- **Volume**: stores persistent data outside container lifecycle (e.g., database files, uploads).
Networks (Communication Between Containers):
- network → Allows the different containers (MariaDB, WordPress, Nginx) to communicate with each other.
- Uses the bridge driver, which is the default way to connect containers.

###  Project Structure Rationale
- Each service in its own directory
- Separation of concerns with `conf/` for config and `tools/` for scripts
- Ensures modularity, maintainability, and subject compliance

---
