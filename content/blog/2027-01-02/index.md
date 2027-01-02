---
title: Windows 95 on an old PC & other shenanigans
date: 2027-01-02T11:20:00
tags: ['devlog']
discussion: true
---

This year in filmschool we're making a shortfilm with 2 groups together. For our idea we need an old computer, with an obscure program that can "control" members of a drug mafia in a weird voodoo way. Of course, I volunteered to take on this task.

## The PC
{{< img src="2027-01-02-1.jpeg" alt="My grandpa's old PC" width="200px" >}}

I knew my grandpa had an old PC lying around with no hard drive in it. This wasn't a problem at all. I was going to strip out all the electronics anyway, and just tape an old laptop motherboard in it. This would be quieter, faster, and more reliable.

{{< img src="2027-01-02-2.jpeg" alt="Old floppy drives from my Grandpa" width="200px" >}}

He also had some floppies lying around, which would be helpful for our story (as USB-sticks weren't really a thing back then).

{{< img src="2027-01-02-5.jpeg" alt="Custom front panel cover" width="200px" >}}

I printed a cover for the big hole with my 3D printer. I also included 2 floppy-disk slots, 2 status LEDs, and 2 buttons.

## The Arduino
{{< img src="2027-01-02-6.jpeg" alt="Arduino UNO to control front panel LEDs" width="300px" >}}

The PC had LEDs in the front panel, and I had LEDs in my printed cover. It would be nice if I could use them, right? I had an old Arduino which I got as a kid, but never really used. This was the perfect opportunity to tinker with it.

I looked up how to wire up the LEDs, and asked Gemini to create a script for me that let the LEDs flicker like there was disk activity. Then, I added a potentiometer to control the brightness, and a button to turn on/off the floppy disk activity LED.

## The Windows 95 install
{{< img src="2027-01-02-3.jpeg" alt="Windows 95 running in DOSBox-X" width="400px" >}}

There was no way I would be able to run Windows 95 directly on a 2015 laptop motherboard. I decided to install Ubuntu Server with a minimal XFCE4 desktop environment, and run Windows 95 in there. I set up autologin on Ubuntu Server, and made XFCE4 start up after login, so it never asks for login credentials.

First, I tried the [v86](https://copy.sh/v86/?profile=windows95) emulator in a browser. It ran smooth, and the interface was user-friendly, but I had a lot of stability issues. Of course this was a dealbreaker, because we don't have time for this on a filmset.

I also tried the [Electron app from felixrieseberg](https://github.com/felixrieseberg/windows95), which uses v86 in the background. This was somewhat more stable, but customizing it was difficult... I tried to set the keyboard layout to AZERTY, but it was constantly complaining about a missing install disk.

At last, I landed on [DOSBox-X](https://github.com/joncampbell123/dosbox-x). I got a Windows 95 OSR 2 ISO online, and followed the [wiki guide](https://github.com/joncampbell123/dosbox-x/wiki/Guide:Installing-Windows-95) to get everything set up. Customizing it was a lot easier. I left the install disk mounted during pre-production, so I could change anything I wanted without Windows complaining. I could also mount other install disks. This is how I installed Visual Studio 6.0 Professional. I set up a script that XFCE runs on startup, which opens DOSBox-X in fullscreen with my configuration file.

## The program
{{< img src="2027-01-02-4.jpeg" alt="Crew95 running on Windows 95" width="300px" >}}

This was largely vibecoded with Gemini in C. I used "This Person Does Not Exist" for the images. I tried it on my Windows 11 PC, and when everything was to taste, I transferred it to Windows 95. Then the problems started...

Gemini turned out to have used 64-bit functions, even though I specified it would be used on a Windows 95 machine (which is 32-bit). Of course this gave a lot of errors.

When that was fixed, it started complaining that the software expected a newer windows version. I started messing with the compiler settings on my Windows 11 PC, but ultimately landed on installing Visual Studio 6.0 Professional on the Windows 95 machine, and compiling it from there. I gave every error the compiler gave me to Gemini, and it told me where to change stuff in the code or VS settings. Finally, it worked!

Version control also was a headache, as Git isn't available for Windows 95, and I didn't want to bother compiling my own executable or learning another version control tool. This is how I did it:

- I write, compile, and build the software on Windows 95 in Visual Studio 6.0 Professional
- I shut down the Windows 95 machine
- In Ubuntu Server I mount the disk image, and use git to commit my changes

## The conclusion
I'm really happy with how it turned out. I learned a lot about electronics and vintage computing, and I'm looking forward to future projects like this. As soon as our shortfilm is out, I'll post the result on this site!
