In cases when an OS is affected by critical system errors or the server is unable to boot properly, the Portal feature called Rescue mode may come in handy.

This feature is suitable for the recovery of most Linux-based operating systems.

## How to use Rescue mode
Imagine that something went wrong with the OS configuration, for example, the GRUB loader configuration file is corrupted, and the server shows a black screen and is unable to boot:

![Error message](https://github.com/ReinekeWriter/portfolio-and-tests/blob/main/how-to-restore-a-dedicated-server-using-rescue-mode-1.png)

This issue might be solved in a number of ways, one of which is using the Rescue mode.

Press the "Reboot to rescue" button in the Customer Portal and wait for an email containing temporary login credentials (this usually takes up to 10 minutes).

Use credentials to access the server via SSH:

The list of available useful commands is displayed upon login.

Now try to recover the GRUB configuration file.

Get the list of available disks and partitions using the lsblk command: