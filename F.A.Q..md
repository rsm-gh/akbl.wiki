Content:
* [Is the software under development? How can I help?](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#is-the-software-under-development-how-can-i-help)
* [**My computer is not supported! What can I do?**](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#my-computer-is-not-supported-what-can-i-do)
* [The block testing window works, but with the default settings. Do not change them!](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#the-block-testing-window-works-but-with-the-default-settings-do-not-change-them)          
* [When I click the application icon nothing happens](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#when-i-click-the-application-icon-nothing-happens)
* [After making changes to a theme the changes are not applied](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#after-making-changes-to-a-theme-the-changes-are-not-applied)
* [The colors I choose on the graphical interface are not the same colors of the keyboard](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#the-colors-i-choose-on-the-graphical-interface-are-not-the-same-colors-of-the-keyboard)
* [The indicator, python bindings, commands and boot options don't work?](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#the-indicator-python-bindings-commands-and-boot-options-dont-work)
* [What's the function of the tempo button / clock icon / right-top corner button?](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#whats-the-function-of-the-tempo-button--clock-icon--right-top-corner-button)
* [**The power-button lights don't work or they have problems**](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#the-power-button-lights-dont-work-or-they-have-problems)
* [When upgrading the system try indicator indicates that the daemon is off](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#when-upgrading-the-system-try-indicator-indicates-that-the-daemon-is-off)
* [I'm having problems to revert a change](https://github.com/rsm-gh/alienware-kbl/wiki/F.A.Q.#im-having-problems-to-revert-a-change)

## Is the software under development? How can I help?

I still maintaining the software but in reality it only changes when people submit bugs or request features. Except for one or two features that I would like to have, I consider that it is almost finished and I spend my programming time maintaining other software.

If you want to help the best you can do is submit bugs, code or help me to add support for a new computer.
Does it only works on GNU/Linux?

Yep, I only support LibreSoftware and that includes developing only for free operating systems.

## My computer is not supported! What can I do?

The standard procedure to add a new computer to the configuration is the following:

1. Download & install alienware-kbl.
2. Launch the program, and open the window Help > Computer Data
3. Create a new bug report:
 1. Add the title "Add support to <model> Computer"
 2. Add the information of your operating system (Name and Version)
 3. Paste the text obtained from the Help > Computer Data window.

What will happen next?

1. I'll take your Computer ID and Vendor ID and I'll add it to the `/usr/share/alienware-kbl/Computers.py` file, in to the computerList dictionary (I'll choose some random/closest configuration for your computer).
2. I'll commit the changes to the testing branch, and I'll request you to download it, install it, and test it.
3. I'll wait to have your feed back (everything works, there are some problems, etc..). Please be specific! and give me as much details as possible!

If after all that your computer is recognized and you have minor problems (Ex: left and right keyboard), I'll commit the fixes, but if some zones are not recognized, I'll ask you to launch `alienware-kbl` as root, and use the `Help > Block Testing` window to find the appropriate hex values. You can refer to the question How to use the Block testing window for more info. Finally I'll add the hex values, and commit the changes to the development code. The computer will be then supported ;}

*If you have any problem performing the steps, post it under the bug that you opened.
How to use the block testing window

## The block testing window works, but with the default settings. Do not change them!

1. Launch `alienware-kbl` as root.
2. Open the window Help > Block Testing
3. Normally the ID Vendor and ID Product will be already filled. If not the software may not support your computer.
4. Click, the Connect button, and the block testing block should be ready to be used.

The block testing will help you to find the hex id's of your keyboard by iterating one by one the different possible hex values. Normally, the only thing you need to do, is to change the Block Number combobox, and click the Test button.

When iterating over the block numbers, everything will be logged. Once that you have found an hex color of a zone, you can directly write the zone name. Here is an example of it:


```
[Device found]: Vendor ID: 6268	 Product ID: 1313


# This test turned on my left speaker
[Command]: Lights off
[TEST]: block: 32	 hex: 0x20	 mode:blink	 speed:1	 color1:#00ff00	 color2: #00ff00


# This test turned on the alienware-kbl logo    
[Command]: Lights off
[TEST]: block: 256	 hex: 0x100	 mode:blink	 speed:1	 color1:#00ff00	 color2: #00ff00 
```    
            
## When I click the application icon nothing happens

It seems that in some distributions there are problems to launch the program with gksu. The simpler way of checking this to launch the program from a root terminal by typing as root `alienware-kbl`.

## After making changes to a theme the changes are not applied

The software offers the possibility of using the graphical interface without root permission. When doing this, the themes need to be saved before applying them, if not the changes will not be visible.

## The colors I choose on the graphical interface are not the same colors of the keyboard

This is a normal thing since the TUI allows choosing any color but the keyboard LEDs are limited. The LED's should display the closer color they can produce (I guess).

## The indicator, python bindings, commands and boot options don't work?

The problem is that those three features use the daemon, so it means that the daemon is off. This is normal on distributions that do not use systemd.

It is possible to manually start the daemon as root `setsid alienware-kbl --start-daemon` but take care having only one instance running.

## What's the function of the tempo button / clock icon / right-top corner button?

That button manages the speed of the theme in the following cases:

* When the section of a theme (keyboard-left, keyboard-right, etc..) has multiple zones
* When some zone has the morph (gradient) mode
* When some zone has the blink mode

Normally the program does not allow to set the speed value equal to 0, so if your theme contain any of the previous cases, you should being able of noticing the speed effects. In case you don't see it, I'd suggest incrementing the speed before opening a bug report.

## The power-button lights don't work or they have problems

This is normal. It is probably the only uncompleted part of the software and I haven't been able to fix it. If you have programming skills it is probably the best contribution that someone could make to the project!

## When upgrading the system try indicator indicates that the daemon is off

That is normal because when making the installation the daemon is restarted. If you want to reset the indicator without rebooting or closing your current session, just exit the current indicator and launch a new instance from the terminal by using `alienware-kbl --start-indicator`. 

It is not advisable to have multiple indicators running at the same time!

## I'm having problems to revert a change

Sometimes the software is not capable of reversing a change. It may happen when configuring new computers or when using the block testing feature.

If you are having problems to revert a change (this happened me once), you can do it by using the proprietary software. Here is a list of the possible ways to install it:

* Use dual boot (never tested, but it will work).
* Install it through wine (never tested).
* Install it through a virtual box (never tested)
* Create a proprietary USB

Please note that most of the solutions (except option D) will make you install proprietary software on your computer! I do not advice it.
