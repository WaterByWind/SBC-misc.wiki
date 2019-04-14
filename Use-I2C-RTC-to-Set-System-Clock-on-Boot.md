## Introduction
Many Single-Board-Computers (SBCs) do not include an onboard hardware Real Time Clock (RTC), typically as a cost-saving.  As a result each time the SBC is restarted (rebooted) it has no reference from which it may set the current time.

For some projects there is no need for an accurate time, or even any wall-clock time reference at all, while other projects do either depend upon or at least benefit from an accurate time.  With most OS distributions for SBCs the expectation is that there will be some form of network connectivity from which time may be set, and this is often more than sufficient.

For cases where setting the system time from the network is either not feasible or not desired, there are several options to add a battery-backed hardware RTC to an SBC.  Such options include (but are not limited to) solutions based upon:
* [Dallas/Maxim DS1307](https://www.maximintegrated.com/en/products/analog/real-time-clocks/DS1307.html)
* [Dallas/Maxim DS3231](https://www.maximintegrated.com/en/products/analog/real-time-clocks/DS3231.html)

## The challenge
The kernel in most SBC OS distributions is built with support for automatically setting its system time from an onboard (integrated) RTC when available, but this support does not generally extend to add-on hardware clocks.  Instead additional custom configuration and implementation may be required to make use of the add-on clock to set the system time rather than being able to leverage native capabilities.

There are many discussions to be found with some basic internet searching, each with differing solutions and each with differing limitations.  The proper choice would depend upon one's requirements for the given target project.  The solution here attempts to be the most complete without unneeded complexity.

