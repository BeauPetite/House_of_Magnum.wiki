# House of Magnum's Web Server Configuration

## Introduction

* Purpose: The server infrastructure acts as the backbone of The House of Magnum, serving as the pivotal online hub for our core functionalities and experiences. It is designed to support our Personal Development Brotherhood by hosting cutting-edge AI chatbots, an online store, and a members' portal. This infrastructure is key to fostering community, offering personalized development tools, and ensuring a secure and private environment for communication and growth. Our server is more than just a technological foundation; it is the virtual space for empowerment, collaboration, and transformation, enabling members to access AI-driven mentorship, connect with one another, and explore resources for personal and professional development. The server hosts:

  - **AI Chatbots**: Providing guidance, support, and personalized advice to help members excel in all life aspects.
  - **Online Store**: Offering curated resources and tools for personal growth and professional achievement.
  - **Members' Portal**: A secure and private platform, akin to a personalized version of a "Discord" server, for members to connect, share, and support each other's growth journeys.

  Additionally, the server is configured with a focus on privacy, security, and scalability, ensuring that as our brotherhood grows, the infrastructure can seamlessly scale to meet increasing demands while maintaining high standards of data integrity and member privacy. The server configuration documentation will detail the technical specifications, setup procedures, and best practices necessary to maintain and enhance this vital infrastructure, with the goal of creating a robust and reliable online hub that supports the community's current and future needs, positioning The House of Magnum at the forefront of personal and professional development.

## Server Hosting Information

  - **Cloud Computing Host Service**: Vultr.com 
  - **CPU**: Quad Core
  - **Memory**: 16G RAM
  - **Storage**: SSD 80 GB NVMe
  - **Network**: multi Gb/s
  - **Server Name**: House-of-Magnum-LA
  - **IP Address**: 66.42.105.42
  - **VPC Los Angeles**: 10.5.112.0/20
  - **VPC Atlanta**: 10.6.112.0/20
  
## Software Information 
  - The Change Log is maintained in an Excel Spreadsheet ---> _[Change Log](https://1drv.ms/x/s!AgxS9zvthONXjDiuUOadz2wrW7BV)_
  - **OS**: Ubuntu 20.04 LTS _next upgrade - November of 2026_
  - **Container**: Docker 25.0.3 build 4debf41
  - **1Password**: op 2.24.0
  - **GitHub**: gh 2.4.0+dfsg1
  - **Shell**: ZSH
  - **VIM Plugins**: vim-plug, nerdtree, vim-airline, vim-airline-themes, auto-pairs, nerdcommenter, indentLine, vim-colors-solarized

## Security Software
  - Vultr Cloud Firewall
  - Uncomplicated Firewall (UFW) 0.36.1

## System Performance Software
  - tuned 2.15.04
