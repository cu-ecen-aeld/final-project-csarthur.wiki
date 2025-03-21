# Overview
This project will implement a microwave signal generator using a Raspberry Pi Zero (W) and an Analog Devices ADF4351 synthesizer IC.  The Raspberry Pi will interact with the synthesizer via a custom kernel driver using the 4351's 32-bit SPI-like interface and will utilize a web server to provide a minimal GUI for interacting with the synthesizer.  A secondary goal to minimize the boot time of the Raspberry Pi as much as possible so that this project could be integrated into a microwave radio system as a field-programmable local oscillator, a motivating factor for developing this project.

Hardware Block Diagram

![](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-csarthur/main/hw_diagram.png)

Software Block Diagram

![](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-csarthur/main/sw_diagram.png)

# Target Build System
This project will use buildroot.

# Hardware Platform
This project will use the Raspberry Pi Zero or Zero W, and I will source the hardware myself.

# Open Source Projects Used
I plan to use the [lighttpd web server](https://www.lighttpd.net/).
I may also refer to David Fannin's [adf4351 Arduino project](https://github.com/dfannin/adf4351) (MIT license) for help implementing the programming algorithm.

# Previously Discussed Content
The development of the kernel driver will be based on previously-discussed content.

# New Content
New content not discussed in class will include writing C code to implement a CGI application to interact with the kernel driver via an HTTP server, as well as implementing a serial data protocol using actual hardware.

# Shared Material
I do not plan to leverage any content from other coursework or previous semesters from either myself or any others.

# Source Code Organization
Buildroot repository will be hosted at [https://github.com/cu-ecen-aeld/final-project-csarthur](https://github.com/cu-ecen-aeld/final-project-csarthur).
The driver will be hosted in in a repository at [https://github.com/csarthur/drv_adf4351](https://github.com/csarthur/drv_adf4351).
The CGI application will be hosted in a repository at [https://github.com/csarthur/adf4351](https://github.com/csarthur/adf4351).

# Team project members:
I, Christopher Arthur, will be developing this project myself.

# Schedule Page
[Project Schedule Page](https://github.com/users/csarthur/projects/1/views/1?groupedBy%5BcolumnId%5D=168292617)