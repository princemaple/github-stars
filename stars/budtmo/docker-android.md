---
project: docker-android
stars: 16320
description: Android in docker solution with noVNC supported, video recording, mcp server and AI-agent
url: https://github.com/budtmo/docker-android
---

Docker-Android is a docker image built to be used for everything related to Android. It can be used for Application development and testing (native, web and hybrid-app).

Gold Sponsors
-------------

Webshare **offers premium residential, ISP, and datacenter proxies at the lowest prices**, with HTTP(S) and SOCKS5 support. 80M+ IPs in 195 countries, a 99.97% success rate, and 10 free proxies to start (no card required). **Get 20% off your first purchase with code BUDTMO20**. Try this now!.

Proxy-Seller gives you reliable proxy infrastructure for any workflow: private residential, mobile (4G/5G/LTE), ISP, and datacenter IPv4/IPv6 proxies, all with HTTP(S) and SOCKS5 support. Tap into 47M+ residential IPs across 220+ locations, target exactly the country, city, or ISP you need, and count on 99.7% uptime backed by 24/7 support. Get 15% off with promo code **BUDTMO**.

Advantages of using this project
--------------------------------

1.  Emulator with different device profile and skins, such as Samsung Galaxy S6, LG Nexus 4, HTC Nexus One and more.
2.  Support vnc to be able to see what happen inside docker container
3.  Support log sharing feature where all logs can be accessed from web-UI
4.  Ability to control emulator from outside container by using adb connect
5.  Integrated with other cloud solutions, e.g. Genymotion Cloud
6.  It can be used to build Android project
7.  It can be used to run unit and UI-Test with different test-frameworks, e.g. Appium, Espresso, etc.
8.  It support (http) docker-android MCP-Server (beta-version)
9.  It support Appium MCP
10.  It support AI-Agent (beta-version) - supported local-LLM server: Ollama, VLLM

List of Docker-Images
---------------------

Android

API

Usage Type

Image with latest release version

Image with specific release version

11.0

30

Development

budtmo/docker-android:emulator\_11.0

budtmo/docker-android:emulator\_11.0\_<release\_version>

12.0

32

Development

budtmo/docker-android:emulator\_12.0

budtmo/docker-android:emulator\_12.0\_<release\_version>

13.0

33

Development

budtmo/docker-android:emulator\_13.0

budtmo/docker-android:emulator\_13.0\_<release\_version>

14.0

34

Development

budtmo/docker-android:emulator\_14.0

budtmo/docker-android:emulator\_14.0\_<release\_version>

11.0

30

Production-like

budtmo/docker-android:emulator\_playstore\_11.0

budtmo/docker-android:emulator\_playstore\_11.0\_<release\_version>

12.0

32

Production-like

budtmo/docker-android:emulator\_playstore\_12.0

budtmo/docker-android:emulator\_playstore\_12.0\_<release\_version>

13.0

33

Production-like

budtmo/docker-android:emulator\_playstore\_13.0

budtmo/docker-android:emulator\_playstore\_13.0\_<release\_version>

14.0

34

Production-like

budtmo/docker-android:emulator\_playstore\_14.0

budtmo/docker-android:emulator\_playstore\_14.0\_<release\_version>

\-

\-

\-

budtmo/docker-android:genymotion

budtmo/docker-android:genymotion\_<release\_version>

\-

\-

\-

budtmo/docker-android:mcp

budtmo/docker-android:mcp\_<release\_version>

List of Devices
---------------

Type

Device Name

Phone

Samsung Galaxy S10

Phone

Samsung Galaxy S9

Phone

Samsung Galaxy S8

Phone

Samsung Galaxy S7 Edge

Phone

Samsung Galaxy S7

Phone

Samsung Galaxy S6

Phone

Nexus 4

Phone

Nexus 5

Phone

Nexus One

Phone

Nexus S

Tablet

Nexus 7

Tablet

Pixel C

Requirements
------------

1.  Docker is installed on your system.

Quick Start
-----------

1.  If you use _**Ubuntu OS**_ on your host machine, you can skip this step. For _**OSX**_ and _**Windows OS**_ user, you need to use Virtual Machine that support Virtualization with Ubuntu OS because the image can be run under _**Ubuntu OS only**_.
    
2.  Your machine should support virtualization. To check if the virtualization is enabled is:
    
    ```
    sudo apt install cpu-checker
    kvm-ok
    ```
    
3.  Run Docker-Android container
    
    ```
    docker run -d -p 6080:6080 -e EMULATOR_DEVICE="Samsung Galaxy S10" -e WEB_VNC=true --device /dev/kvm --name android-container budtmo/docker-android:emulator_14.0
    ```
    
4.  Open _**http://localhost:6080**_ to see inside running container.
    
5.  To check the status of the emulator
    
    ```
    docker exec -it android-container cat device_status
    ```
    

Using Nvidia GPU
----------------

1.  Make sure you have already installed and configured all needed nvidia components, e.g. nvidia-smi
    
2.  Run Docker-Android container
    
    ```
    docker run -d -p 6080:6080 -e EMULATOR_DEVICE="Samsung Galaxy S10" -e WEB_VNC=true -e EMULATOR_GPU=host -e NVIDIA_DRIVER_CAPABILITIES=all --device /dev/kvm --gpus all --name android-container budtmo/docker-android:emulator_14.0
    ```
    
3.  Make sure that Nvidia GPU is used
    
    ```
    docker exec -it android-container adb shell dumpsys SurfaceFlinger | grep -i GLES
    ```
    

**Note:** With `EMULATOR_GPU=host` on NVIDIA, the emulator renders on the GPU and runs headless, but its screen is black. Android works normally, so ADB, Appium and tests are unaffected. However, Some of Android's screen-composition shaders fail to compile on that path, so every captured frame is black. This affects noVNC, scrcpy, `screencap`, `screenrecord` and Appium screenshots.

Using AMD or Intel GPU
----------------------

1.  Make sure the host has a working Mesa driver (`amdgpu`/`i915`) and a render node, e.g. `ls -l /dev/dri/renderD128`
    
2.  Run Docker-Android container, passing the render node and its group so that the emulator user can open it
    
    ```
    docker run -d -e EMULATOR_DEVICE="Samsung Galaxy S10" -e EMULATOR_GPU=host --device /dev/kvm --device /dev/dri/renderD128 --group-add $(stat -c %g /dev/dri/renderD128) --name android-container budtmo/docker-android:emulator_14.0
    ```
    
3.  Make sure that the GPU is used
    
    ```
    docker exec -it android-container grep "Selecting Vulkan device" /home/androidusr/logs/device.stdout.log
    ```
    

The emulator runs headless (`-no-window`), so noVNC does not show it, but ADB, Appium and `screencap` screenshots work. Tested with an AMD Radeon RX 5700 XT (RADV NAVI10) and the integrated GPU of a Ryzen 7 5700G (RADV RENOIR).

Persisting data
---------------

The default behaviour is to destroy the emulated device on container restart. To persist data, you need to mount a volume at `/home/androidusr`: `docker run -v data:/home/androidusr budtmo/docker-android:emulator_14.0`

WSL2 Hardware acceleration (Windows 11 only)
--------------------------------------------

Credit goes to Guillaume - The Parallel Interface blog

Microsoft - Advanced settings configuration in WSL

1.  Add yourself to the `kvm` usergroup.
    
    ```
    sudo usermod -a -G kvm ${USER}
    ```
    
2.  Add necessary flags to `/etc/wsl.conf` to their respective sections.
    
    ```
    [boot]
    command = /bin/bash -c 'chown -v root:kvm /dev/kvm && chmod 660 /dev/kvm'
    ```
    
    Then, using PowerShell, open a notepad on `notepad $env:USERPROFILE\.wslconfig`. Inside, put these other flags:
    
    ```
    [wsl2]
    nestedVirtualization=true
    ```
    
3.  Restart WSL2 via CMD prompt or Powershell
    
    ```
    wsl --shutdown
    ```
    

`command = /bin/bash -c 'chown -v root:kvm /dev/kvm && chmod 660 /dev/kvm'` sets `/dev/kvm` to `kvm` usergroup rather than the default `root` usergroup on WSL2 startup.

`nestedVirtualization` flag is only available to Windows 11.

If this setup does not work, you may have an old WSL version. In that case, ignore `\.wslconfig` and put everything on `/etc/wsl.conf`, including the `[wsl2]` flag.

Talk to Your Emulator: AI-Agent & MCP
-------------------------------------

Control the emulator in plain language, e.g. _"open the Settings app"_, powered by your own local LLM (Ollama or vLLM). Ready-to-run examples:

1.  Docker-Android MCP + AI-Agent
2.  Appium MCP + AI-Agent

Use-Cases
---------

1.  Build Android project
2.  UI-Test with Appium
3.  Control Android emulator on host machine
4.  SMS Simulation
5.  Jenkins
6.  Deploying on cloud (Azure, AWS, GCP)

Custom-Configurations
---------------------

This document contains information about configurations that can be used to enable some features, e.g. log-sharing, etc.

Genymotion
----------

For you who do not have ressources to maintain the simulator or to buy machines or need different device profiles, you can give a try by using Genymotion SAAS. Docker-Android is integrated with Genymotion on different cloud services, e.g. Genymotion SAAS, AWS, GCP, Alibaba Cloud. Please follow this document for more detail.

Emulator Skins
--------------

The Emulator skins are taken from Android Studio IDE and Samsung Developer Website

USERS
-----

PRO VERSION
-----------

Due to high requests for help and to be able to actively maintain the projects, the creator has decided to create docker-android-pro. Docker-Android-Pro is a sponsor based project which mean that the docker image of pro-version can be pulled only by active sponsor.

The differences between normal version and pro version are:

Feature

Normal

Pro

Comment

user-behavior-analytics

Yes

No

\-

AI-Agent

No

Yes

Currently supported local-LLM server: Ollama, VLLM, It can also control emulator via REST-API

proxy

No

Yes

Set up company proxy on Android emulator on fly

language

No

Yes

Set up language on Android emulator on fly

Older Android version

No

Yes

Support other newer Android version e.g. Android 9 and Android 10

Newer Android version

No

Yes

Support other newer Android version e.g. Android 15, Android 16, Android 17, etc

root-privileged

No

Yes

Able to run command with security privileged

Selenium 4.x integration

No

Yes

Running Appium UI-Tests againt one (Selenium Hub) endpoint for Android- and iOS emulator(s) / device(s)

multiple Android-Simulators

No

Yes (soon)

Save resources by having multiple Android-Simulators on one docker-container

Google Play Store

No

Yes (soon)

\-

Video Recording

No

Yes (soon)

Helpful for debugging

List pro-version images:

Android

API

Usage Type

Image with latest release version

Image with specific release version

9.0

28

Development

budtmo2/docker-android-pro:emulator\_9.0

budtmo2/docker-android-pro:emulator\_9.0\_<release\_version>

10.0

29

Development

budtmo2/docker-android-pro:emulator\_10.0

budtmo2/docker-android-pro:emulator\_10.0\_<release\_version>

11.0

30

Development

budtmo2/docker-android-pro:emulator\_11.0

budtmo2/docker-android-pro:emulator\_11.0\_<release\_version>

12.0

32

Development

budtmo2/docker-android-pro:emulator\_12.0

budtmo2/docker-android-pro:emulator\_12.0\_<release\_version>

13.0

33

Development

budtmo2/docker-android-pro:emulator\_13.0

budtmo2/docker-android-pro:emulator\_13.0\_<release\_version>

14.0

34

Development

budtmo2/docker-android-pro:emulator\_14.0

budtmo2/docker-android-pro:emulator\_14.0\_<release\_version>

15.0

35

Development

budtmo2/docker-android-pro:emulator\_15.0

budtmo2/docker-android-pro:emulator\_15.0\_<release\_version>

16.0

36

Development

budtmo2/docker-android-pro:emulator\_16.0

budtmo2/docker-android-pro:emulator\_16.0\_<release\_version>

17.0

37

Development

budtmo2/docker-android-pro:emulator\_17.0

budtmo2/docker-android-pro:emulator\_17.0\_<release\_version>

9.0

28

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_9.0

budtmo2/docker-android-pro:emulator\_playstore\_9.0\_<release\_version>

10.0

29

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_10.0

budtmo2/docker-android-pro:emulator\_playstore\_10.0\_<release\_version>

11.0

30

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_11.0

budtmo2/docker-android-pro:emulator\_playstore\_11.0\_<release\_version>

12.0

32

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_12.0

budtmo2/docker-android-pro:emulator\_playstore\_12.0\_<release\_version>

13.0

33

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_13.0

budtmo2/docker-android-pro:emulator\_playstore\_13.0\_<release\_version>

14.0

34

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_14.0

budtmo2/docker-android-pro:emulator\_playstore\_14.0\_<release\_version>

15.0

35

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_15.0

budtmo2/docker-android-pro:emulator\_playstore\_15.0\_<release\_version>

16.0

36

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_16.0

budtmo2/docker-android-pro:emulator\_playstore\_16.0\_<release\_version>

17.0

37

Production-like

budtmo2/docker-android-pro:emulator\_playstore\_17.0

budtmo2/docker-android-pro:emulator\_playstore\_17.0\_<release\_version>

\-

\-

\-

budtmo2/docker-android-pro:agent

budtmo2/docker-android-pro:agent\_<release\_version>

\-

\-

\-

budtmo2/docker-android-pro:selenium

budtmo2/docker-android-pro:selenium\_<release\_version>

This document contains detail information about how to use docker-android-pro.

Bronze Sponsors
---------------

Byteful supplies ethical residential, mobile, ISP, and datacenter proxies, plus scraping and AI automation tools. **Use code DOCKERANDROID10: 10% off residential proxies.**

LICENSE
-------

See License
