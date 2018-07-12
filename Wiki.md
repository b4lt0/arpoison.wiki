# Welcome to the arpoison wiki!
[https://github.com/b4lt0/arpoison.git](https://github.com/b4lt0/arpoison.git)
### Here the instruction to clone it:
<pre><font color="#EF2929"><b>root@b4lt0</b></font>:<font color="#729FCF"><b>~</b></font># git clone > > https://github.com/b4lt0/arpoison.git
Cloning into &apos;arpoison&apos;...
remote: Counting objects: 39, done.
remote: Compressing objects: 100% (33/33), done.
remote: Total 39 (delta 13), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (39/39), done.
</pre>

### Move within the folder:

<pre><font color="#EF2929"><b>root@b4lt0</b></font>:<font color="#729FCF"><b>~</b></font># cd arpoison/</pre>

### Make it executable:

<pre><font color="#EF2929"><b>root@b4lt0</b></font>:<font color="#729FCF"><b>~/arpoison</b></font># chmod +x arpoison</pre>

## Run!

<pre><font color="#EF2929"><b>root@b4lt0</b></font>:<font color="#729FCF"><b>~/arpoison</b></font># ./arpoison --help
./arpoison - Send arbitrary ARP replies
Usage: ./arpoison [-i interface] -s ip_address -t dest_ip
    -i    interface to send on
    -s    IP address we are claiming to be
    -t    IP address of recipient
    -m    Ethernet MAC address of recipient
</pre>