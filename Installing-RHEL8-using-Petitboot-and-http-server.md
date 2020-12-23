Managed to provision RHEL 8.3 on the first node.

A quick guide on how to:

### On the foreman server
1. Copied the rhel-8.3-ppc64le-dvd.iso file into the foreman server.
2. Mounted the file to get the following directory

```bash
mount -o loop installation_directory/rhel-8.3-ppc64le-dvd.iso /installation_directory/rhelfiles
```

![mounted-files](https://user-images.githubusercontent.com/74144741/102907055-2909ac80-447e-11eb-8fc2-7b5206ec7869.png)


3. Enter the directory and run the next command to start an http server on with the content of the directory

```bash
python3 -m http.server --b 10.30.4.1
```

### On the SOL console (indise the BMC System Management interface)

1. Run the following command to asign private ip address to the node

```bash
ip addr add 10.30.4.20/24 dev enp1s0f0
ip link set enp1s0f0 up
```

2. Enter to the petitboot menu and press n
3. Copy the next urls and boot args into their designated spots

```

Kernel - http://10.30.4.1:8000/ppc/ppc64/vmlinuz
Initrd - http://10.30.4.1:8000/ppc/ppc64/initrd.img
boot arguments - inst.repo=http://10.30.4.1:8000/ inst.text ipv6.disable=1 ifname=enp1s0f0:50:6b:4b:fb:4e:52 ip=10.30.4.20::10.30.4.1:24:bu-21-7:enp1s0f0:none‏

```

> :warning: note that the boot arguments in the picture do not match the ones above, just ignore it

![petitboot-arguments](https://user-images.githubusercontent.com/74144741/102908021-881bf100-447f-11eb-9766-5220cab1182f.png)

4. Now chose the user item in the main petitboot menu

5. Let the node reboot itself and you will get to the installation program.

6. after some loading, you will get to a textual installation menu, on which you will have to complete some of the initial installation arguments and options like:
* username and password
* installation storage device 
* language
* etc

![text-install-menu](https://access.redhat.com/webassets/avalon/d/Red_Hat_Enterprise_Linux-7-Installation_Guide-en-US/images/8a52c08b5ebaa30a2e5fd55445270aa9/preinstall_hub_txt.png)

you can read about it [here](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/installation_guide/sect-installation-text-mode-s390) (although its for RHEL7)

7. after the installation is completed, the system will reboot and again will give us the option to load the petitboot. although not needed, in this stage we can see in the petitboot menu that the installation was successful because it will show us the option of booting the new OS. when continuing to the boot itself, we will again face a text menu, just to accept the license agreement or something.. don't worry just do it and there you go! it should boot normaly.