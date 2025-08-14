Task 7 – Netdata Monitoring Setup
📌 Objective

Deploy Netdata, a real-time performance monitoring tool, inside a Docker container to monitor system metrics like CPU usage, memory, disk, and network activity.

🛠 Steps Performed
1. Create and Run Netdata Container

Pulled the official netdata/netdata image and ran it in detached mode:

docker run -d --name=netdata -p 19999:19999 netdata/netdata

2. Verify the Running Container

docker ps

This confirms the Netdata container is running.

3. Access Netdata Dashboard

Open a web browser and visit:

http://localhost:19999


If running on a VM or remote server, replace localhost with your machine’s IP address.

📊 Netdata Dashboard

Once opened, the dashboard provides:

CPU Utilization

Memory Usage

Disk Read/Write

Network Traffic

Real-time visual graphs

✅ Outcome

Netdata successfully deployed in Docker, accessible via http://localhost:19999, providing real-time monitoring of system performance.
