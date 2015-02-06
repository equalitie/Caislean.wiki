Documentation for setting up the infrastructure.

# Information to provide

Some data cannot be determined by the automatic installation system and consequently have to be provided during installation:

- administration (root) password
- an SSH public key
- domain name
- email address

# Steps

## Order a dedicated server

Requirements:

- the operating system must be the latest Debian stable
- the server must have at least 2GB RAM, 500GB hard disk, 100Mbit/s bandwidth
- remote access to the screen and keyboard with KVM/IP is necessary to setup full-disk encryption at install time

## Initial Debian setup

Access the remote console to take control of the installation process, as specified by the hosting provider.

### Required packages

Make sure the following packages are installed:

- ``openssh-server``
- ``python`` version 2.4 or later

### Configuration

- enter root password
- partitioning
- full disk encryption (if possible)

### Finish installation

Reboot the server when the installation is complete

## Setup local machine

### Install Ansible

Probably available in your distro's repository

### Clone the sec_comms repository

### Configure local Ansible installation

- provide IP address of the server

## Finish installation

Push Ansible recipes to the server