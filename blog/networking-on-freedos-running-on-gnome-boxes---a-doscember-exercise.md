Networking on FreeDOS running on Gnome Boxes - a #DOScember exercise

For this year's #DOScember (which I found out only yesterday), here's a "tip":

If you are trying to have TCP networking on a FreeDOS instalation running
inside Gnome Boxes, this is what you need to do:

1. download the live CD
2. use the live CD to install FreeDOS (full installation)
3. after installation, shutdown the VM
4. rightclick on your VM, go to "Preferences" and "Edit Configuration":

	Here, where you see
	<pre>
	<script style="display: inline;">
	    <interface type="user">
	      <mac address="..."/>
	      <model type="rtl8139"/>
		  <...>
	    </interface>
	</script>
	</pre>
	change it to
	<pre>
	<script style="display: inline;" type="mytype">
	    <interface type="user">
	      <mac address="..."/>
	      <model type="pcnet"/>
		  <...>
	    </interface>
	</script>
	</pre>

5. boot up FreeDOS, and you should have network, with the DHCP client giving
you a working IP.

Gnome Boxes uses virtio, and for systems that do not support it it emulates a
Realtek RTL8139 by default. FreeDOS does not support virtio, but it does
support RTL8139 - I do not know why RTSPKT.COM fails in this scenario. Instead
of debuging it (December is ending soon!), I changed the interface to an AMD
PCnet, which is also supported out of the box... and this one works.

And how do you make sure your network is operating correctly? Well, you'll find
plenty of useful network utilities in C:\NET\MTCP (and the rest of that NET
directory is worth taking a look!), including a PING.EXE!

But, but... PING works fine, but some other network commands (wget, for eg.)
don't! Why?

Well... FreeDOS comes with two different network stacks (three actually, but I
won't even talk about the third), MTCP and WATTCP. While MTCP has DHCP working
fine... WATTCP doesn't (don't ask me why, remember what I said about no time
for debug!). Not a problem, tho: run C:\NET\MTCP\DHCP.EXE and it will end up by
telling you the configured network (IP, etc.), and you can just EDIT
C:\FREEDOS\WATTCP.CFG that should be saying

<pre>
my_ip = dhcp
</pre>
and change it to instead say
<pre>
my_ip = 10.0.2.15
netmask = 255.255.255.0
gateway = 10.0.2.2
nameserver = 10.0.2.3
</pre>

And voilá, wget now works! Of course...

* wget does not support https correctly
* htget does not support https at all
* sshdos and scpdos do not work
* links does not work (the lite version neither)
* lynx does not work

So, hm, how do I get something that works, hm? Well... We have the graphical
browser (email client and more) arachne installed (remember when I said at the
beginning to do a full install?), and it has multiple ways of network
support... but, just like with WATTCP, now that we have MTCP handling our
network, we can just configure it to use those settings (ip, netmask, etc...)
only, if I do, Arachne freezes.

There's another browser installed, however: dillo! When I tried it, it wasn't
able to resolve any address, but it looks like that's because it uses WATTCP
and not the system's default, so I had to

> COPY C:\FREEDOS\WATTCP.CFG C:\NET\DILLO\ETC\WATTCP.CFG

and now the browser works... or does it? It solves the addresses, but clicking
on links or typing addresses didn't do anything... until I clicked on a link
that gave me a forbidden error - and that made me think that... well, it is an
https issue (tldr: it's not working) joining the fact that it is very hard to
find a corner of the web that doesn't force you to https. Fortunately there's
[http://neverssl.com](http://neverssl.com) that exists exactly to be a
non-https website!

So, now I have a web browser, but without https support...

Running FDIMPLES (FreeDOS package manager) I saw the entire list of what was
installed, and saw a couple of useful things there to try that are not on
`C:\NET`: `curl` and `rsync`, they're at `C:\FREEDOS\BIN\`.

`curl` works as expected - for http, but for https it fails (lack of
randomness). So many issues (and old versions of things) - should I be using a
development version of FreeDOS instead?

As for rsync... this version does not have ssh support.

#### So... what now?

There's no conclusion to be had, this was just me spending a couple of hours
playing with FreeDOS, running it on Gnome Boxes, and seeing what's the state of
its networking stuff. I guess my next step would be to figure out what would be
my favorite way of getting files moving across the host machine and FreeDOS (an
http server? an ftp server? mounting the FreeDOS filesystem on the host?) - I
wanted to try [mTCP's fork with UTF8
support](https://github.com/jhpyle/mTCP)... But I suspect all of that will be
left for next #DOScember!

*Note: if you were trying to read this blog post on [planeta
tilde](https://tilde.pt/~marado/planeta/), try directly [on my
blog](https://tilde.pt/~marado/blog/networking-on-freedos-running-on-gnome-boxes---a-doscember-exercise.html)
instead, as this blog post contains XML that the planet software fails to
process correctly.*

tags: dos, doscember, freedos, gnome-boxes, gnome, boxes, vm, wattcp, rtl8139, pcnet, mtcp, tcp, wget, htget, ssh, links, lynx, https, neverssl, arachne, dillo, fdimples, curl, rsync, planeta, tilde, en
