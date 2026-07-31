We also provide Hedy as an application which can be run locally. This might be a nice alternative to our [online service](https://hedy.org) in case of poor internet connectivity in the classroom, or if you or your school has privacy concerns around having students use online tools.

Offline Hedy is currently available for:
- Windows x64
- MacOS Intel and Silicon
- Ubuntu x64 and arm64

There are two ways you can use Offline Hedy: you can either download the application on the laptops of every student (individual hosts) or you can use **one** machine to host the application and let each student connect to the host machine via a local network (single host).
<img width="1280" height="720" alt="Hedy_manual_modes" src="https://github.com/user-attachments/assets/b90977b7-63ca-405a-bf95-b641dca31b97" />
If you simply want your students to have access to and be able to work on the problems, it is recommended to use this first mode where you download Offline Hedy on every laptop. This is slightly more tedious to set up as you have to download it on every computer, but will be easier during 'everyday use'. This does come with the downside that you, the teacher, cannot check the work of your students. (This mode is also recommended for use in outreach-like events where access to the problems is more important than checking the code and giving a grade.)

The single host mode might be preferred if you want to enjoy the full capabilities our online service offers or if the operating system of the student machines is not supported. In this mode the host computer acts as the server on which the website is hosted. So, your students can easily connect to Offline Hedy using only their browser and you will be able to use it as you would our online service. You can create classes, alter which exercises are shown to your students, and check the submitted code. However, to do this you must still have a local network set up to which all laptops are connected. 

In the following steps [How to download](#how-to-download) and [Installing and launching Offline Hedy](#installing-and-launching-offline-hedy), we shall provide instructions on how to install Offline Hedy on a single machine. This has to be repeated for every machine on which you want to set up Offline Hedy. How to use Offline Hedy in these two different modes will be explain in [Using Offline Hedy](#using-offline-hedy).

# How to download

To download Offline Hedy, visit the [Releases page](https://github.com/hedyorg/hedy/releases), click on the latest release, and scroll to the bottom to find a series of zip files under 'Assets' (e.g. `offlinehedy-x.y.z-macos-intel.zip`). The names of these zip files are structured in the following way: `offlinehedy-[Release Name]-[Operating System]-[Architecture].zip`. Please choose the file which fits your operating system. 

- `offlinehedy-x.y.z-windows-x64.zip` should work for most Windows systems.
- To find whether you need the Intel or Silicon build as a MacOS user, please take a look at which processor/chip your system has by going to `About This Mac` found in the dropdown menu from the Apple logo in the top-left corner. If the chip is made by Intel please choose the Intel build, otherwise (if the chip is an M-series processor, like `Apple M4`) please choose the Silicon build.
- For Ubuntu users the architecture can be found using `uname -m`. Please note that `x86_64` needs the `x64` build.

If your operating system and/or architecture is not supported please let us know!

# Installing and launching Offline Hedy

In the following section the installation instructions shall be split up for each operating system:
- [Windows](#installing-on-windows)
- [MacOS](#installing-on-macos)
- [Ubuntu](#installing-on-ubuntu)

## Installing on Windows

1. Unpack the downloaded zip-file in the wanted location by right-clicking the file and selecting 'Extract All...'.
1. Open the extracted folder and launch the Hedy executable.
<img width="1670" height="848" alt="Extracted folder" src="https://github.com/user-attachments/assets/91372248-193f-4813-9bbf-6a844909e6dc" />
1. (On first launch) you will probably get a security warning from Microsoft Defender SmartScreen warning you about the unrecognised app.
<img width="534" height="500" alt="Windows SmartScreen defender screenshot" src="https://github.com/user-attachments/assets/6d195b31-0ce6-489f-8355-07d994bfa453" />
1. Press <u>More info</u> and click <b>Run anyway</b>.
<img width="534" height="500" alt="Windows SmartScreen defender screenshot more info" src="https://github.com/user-attachments/assets/3220647d-0624-4a1e-86e0-f71fb2ecab5b" />
1. This shall then open a Command Prompt window, which, in turn, will open a browser window.
1. You will most likely also get a notification from Windows Firewall asking whether or not you want Hedy to be able to access the local network. It is necessary to allow this if you want to use the aforementioned single host setup. For the individual hosts, it does not matter if you allow this or not.
1. If everything worked correctly you should now see the Hedy homepage.


## Installing on MacOS

1. Unpack the downloaded zip-file.
2. 

## Installing on Ubuntu

Test

# Using Offline Hedy

