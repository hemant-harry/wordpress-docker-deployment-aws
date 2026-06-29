# Dockerized WordPress with MySQL on AWS EC2

## Project Overview

This project demonstrates how to deploy a WordPress application using Docker on an AWS EC2 instance.

The setup consists of two Docker containers:

- WordPress Container
- MySQL Container

Persistent storage is implemented using Docker Volumes (Host Bind Mount) so that application data remains safe even if the WordPress container is deleted and recreated.

---

## Technologies Used

- AWS EC2
- Docker
- MySQL
- WordPress
- Linux (Amazon Linux)
- Docker Volumes

---

## Architecture

EC2 Instance

│

├── WordPress Container

│

└── MySQL Container

│

└── Persistent Data (/mydata)

---

## What I Learned

- Launching Docker containers
- Running MySQL in Docker
- Running WordPress in Docker
- Connecting multiple containers
- Docker Networking
- Bind Mounts
- Persistent Storage
- Accessing application using EC2 Public IP
- Container recreation without data loss

---

## Key Observation

I deleted the WordPress container and created it again.

The website became available again without losing any previous data because the database files were stored in a persistent bind mount.

This demonstrates how Docker volumes help preserve application data in real-world deployments.

---

## Screenshots

Project screenshots are available inside the screenshots folder.