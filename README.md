# WordPress Deployment using Ansible

## Project Overview

This project automates the deployment of a WordPress website using Ansible.

## Technologies Used

- Amazon EC2
- Amazon Linux 2023
- Ansible
- Nginx
- PHP
- MariaDB
- WordPress

## Project Structure

- roles/common
- roles/db
- roles/web
- inventory
- group_vars
- site.yml

## Features

- Installs Nginx
- Installs PHP
- Installs MariaDB
- Creates WordPress database
- Creates WordPress user
- Downloads WordPress
- Configures Nginx
- Generates wp-config.php
- Uses Ansible roles
