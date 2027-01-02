NetBSD installation tips

Is 2027 going to be the year of NetBSD on the desktop?

I don't know the answer to that - what I know is that there's been a surge of interest in NetBSD, boosted by their stance regarding LLM-generated contributions (tldr: don't). I haven't used NetBSD for more than twenty years - but the desire to try it again has been growing. New year, new pet projects, right? There we go...

There is a live CD NetBSD ISO, useful to try it on your hardware before commiting to actually installing there. But I'm not ready for even that just yet - I am more curious about the software stack in it, or what would it take for me to use a NetBSD installation for my main personal computer. So, I decided to start by the (easier and well supported) option or running a VM with it.

In case this is useful to anyway... I'm using the currently latest NetBSD (11.1), a VM running on Gnome Boxes. I decided to give 4Gb of RAM an 20Gb disk space to the VM - but I'm not sure how suitable that is or not (I wouldn't recommend less, however).

#### Installation

Installing it is quite straight forward, but there are a couple of useful things to take into consideration:

Don't 'next, next, next'. When you arrive to the configuration step... configure. That means, start by choosing the first option in the configuration screen, and "configure network". It is pretty straight forward (next, autoconfigure, etc.) but these configurations will take - and that is also going to lead you to the part where you name your machine (leave "your DNS domain" blank).

On the "enable installation of packages" the default is "install", but that does not mean 'everything is ready for you to then install whatever you want', it means 'you need to enter here in otder to install'. Which is probablly what you want, so "configure" that option too - just enter it and accept the defaults, that will configure pkgin (NetBSD's software package installer) on your system. Even if you are not planning on installing anything from source, you should do the same thing for pkgsrc - it will leave your system ready to install from source if you ever change your mind, and if you don't... well, it won't bother you either.

Don't forget to "Enable xdm" (assuming you want a graphical interface), and to 'Add a user'.

The end of the installation process is quite anticlimatic - you'll need to choose the option "reboot your computer".

#### First boot?

Once you've rebooted your VM, you'll have it boot into X and from there into its default DE. One of the applications already open is a terminal, which is great since there's where I did my first change:

<pre>
$ su -
# pkgin in bash
# chsh -s $(which bash) root
# chsh -s $(which bash) marado # or whatever your local username is
</pre>

It's not that I didn't find ksh charming back in the day, but even then I prefered bash, and nowadays... well, I'm just not interested in changing shells. This makes me happy enough, even if I don't have the `.bash_profile` and other configurations I grew used to.

With this dealt with, my next step is to move to a DE of my choice. I know that KDE's support on NetBSD is... incomplete? Well, in truth I don't really know exactly what the state of KDE is on NetBSD, so I think I'm going to give it a spin. I might later on want to switch into SonicDE, but they don't have NetBSD packages yet and, well, whatever is the current KDE state on NetBSD will probably inform me of what can I expect of SonicDE later. If the KDE experience turns out not being acceptable, if I don't want to work on that I might 'fallback' to XFCE, which supposedly works very well on NetBSD.

But how? Still in the terminal...

<pre>
# pkgin in desktop-installer
# desktop-installer
</pre>

This will lead you to a text menu where you have several choices: the default CTWM, Gnome, KDE, LXDE, LXQT, MATE, XFCE and "custom" (which I did not choose to know what will it lead you to).

#### Oops - things broke!

If you end up in a sittuation where your system is broken (for eg., you decided to install KDE with the previous instructions, only it doesn't boot), then what you can do is boot as a single user. That will land you in a shell, without your keyboard layout configured, and your partitions available read-only. Find what you want to edit or change or fix (eg.: something in /root/.xinitrc), and make that mount point writable: `mount -u /`. (Yes, my solution for 'KDE doesn't run' was to just change the configuration to make it run ctwm again, instead... I'll get back to it - eventually!)

#### Some final words

At some point in time, I was used to deal with a quite heterogeneous bunch of different UNIX-style systems. But in time everything I did was reduced to GNU/Linux. This experiment is already showing me how much I am used to rely on things that aren't standard UNIX... It's not simply that I wanted to check the memory usage and typed `free` instead of `top`, it is that once I remembered that difference, instead of deciding to just do a `top -n1|grep ^Memory` I did a `pkgin in free` instead. Which also already gives me a few hints on what could I start doing, if I really pick up NetBSD as a hobby for 2027... I guess I could start with implementing a few more options on NetBSD's free...

<pre>
netbsd# free --help
Usage: free [-k|-m]

gnu/linux# free --help
Usage:
 free [options]

Options:
 -b, --bytes         show output in bytes
     --kilo          show output in kilobytes
     --mega          show output in megabytes
     --giga          show output in gigabytes
     --tera          show output in terabytes
     --peta          show output in petabytes
 -k, --kibi          show output in kibibytes
 -m, --mebi          show output in mebibytes
 -g, --gibi          show output in gibibytes
     --tebi          show output in tebibytes
     --pebi          show output in pebibytes
 -h, --human         show human-readable output
     --si            use powers of 1000 not 1024
 -l, --lohi          show detailed low and high memory statistics
 -t, --total         show total for RAM + swap
 -s N, --seconds N   repeat printing every N seconds
 -c N, --count N     repeat printing N times, then exit
 -w, --wide          wide output

     --help     display this help and exit
 -V, --version  output version information and exit

For more details see free(1).
</pre>

tags: netbsd, unix, kde, sonicde, xfce, bash, ctwm, gnome, boxes, gnome-boxes, vm, xdm, desktop-installer, pkgin, pkgsrc, free, en
