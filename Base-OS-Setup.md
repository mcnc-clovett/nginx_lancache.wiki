# Prerequisites

* Linux distributions supported:
  * Debian 13 (preferred)
  * Ubuntu 22.04 LTS
* Hardware (or VM) minimum requirements:
  * 2 CPU cores
  * 8 GB of RAM
  * 100 GB disk space
  * Gigabit ethernet (multi gig preferred) connected
* A static IP address

# Debian 13 Setup

Let's walk through the setup of our base operating system, Debian Linux.

## Virtual Machine

If you're going to install the caching server on a VM, step through your normal setup process and assign resources given the minimums listed above. You'll need the installation ISO from [https://www.debian.org](https://www.debian.org) to attach to the virtual CD drive.

### Notes on Hyper-V

* Use a **Generation 2** VM type
  * Turn off **Secure Boot**
* Turn on **Guest Services**
* Ensure the VM is set to **Always Turn On**

## Physical Machine

Should you choose to use a physical machine, ensure that it meets the requirements above and that no-one minds the hard drive being wiped. You'll need to download the ISO from [https://www.debian.org](https://www.debian.org) and write it to a USB drive with a tool such as [Etcher](https://etcher.balena.io/#download-etcher).

Once you have the ISO written to your USB drive, insert the USB into your chosen machine and ensure it is set to boot to the USB drive.

* _Note: Also ensure that the power settings in the BIOS of the machine will turn it back on in the event of a power failure._

## Operating System Installation

Once you boot your new server via the installation media, you should be presented with a screen similar to the following:

<img width="600" alt="Grub Boot" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/cc169177-54ff-4f10-a8df-332a193b20ad">

Choose `Graphical install` by pressing `Enter`. This will launch the Debian Installer. Click through your language preferences until you are greeted with a `Configure the network` screen. If you have reached this page, the installer has picked up an IP address via DHCP. To set a static address as required, click the `Go Back` button:

<img width="600" alt="Configure the network" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/b8b693a6-62c7-4a45-8ced-1e512eca2ea5">

You will then be presented with the option to manually configure the IP address. Choose `Configure network manually` and click `Continue`:

<img width="600" alt="Screenshot 2024-02-06 at 17 57 27" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/5f578355-9aee-4e75-b8aa-f3c722dfccff">

On this page, enter an IP address that is unused and outside of your current DHCP scope. You'll want to ensure that this IP address does **_not_** currently have a NAT rule in your firewall. There is no need for the server to be accessible from the Internet. Enter in an IP address and click `Continue`:

<img width="600" alt="IP Address" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/131caf93-2c2b-418f-845b-46c1cd4add1e">

Enter in the net mask, or subnet mask, for the network the server is in, then click `Continue`:

<img width="600" alt="Netmask Configuration" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/5f677b85-edda-40d8-96f4-c90d25c09e4d">

Enter in the default gateway for the subnet the server is in, then click `Continue`:

<img width="600" alt="Default Gateway Config" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/205f0619-0ab4-4d47-9b05-81b5af5b8089">

Now you must enter the IP addresses of your internal DNS servers, separated by spaces. If you do not have internal DNS servers, enter in the external DNS servers you use on your network. Click `Continue`:

<img width="600" alt="DNS server config" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/4011a9c0-33cc-4757-980c-70f5aebb3948">

Now we give your server a descriptive name and click `Continue`:

<img width="600" alt="Hostname Config" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/61d1486e-b577-4fda-ba8e-74174ef90af1">

Then enter the local domain name for your network and click `Continue`:

<img width="600" alt="Domain name config" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/749c13d4-977d-4d9b-a5ae-c3b20041fe85">

You must now create a "root" user password. Please make this password secure and store it safely. This "root" account is the administrative account for the server. Once you have confirmed your password, click `Continue`:

<img width="600" alt="Root password config" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/c51389e2-9e7c-43f3-a153-ab8cc7316427">

Next, you'll create a normal account that you'll use with SSH to access the server remotely. This page in the user's name, not the account name. Enter the user's name and click `Continue`:

<img width="600" alt="New User Name" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/180fac9e-980b-449a-8ed4-76064cd6ca8f">

This is where we assign the account name that will be used on the login prompts. Enter the account name and click `Continue`:

<img width="600" alt="Account Name creation" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/20127b1b-9177-4f33-99e2-d3c989ec2223">

Now assign a secure password for this new account and click `Continue`:

<img width="600" alt="Create password for normal account" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/6aa70ac9-f5cd-42c0-93dd-974d643bc9fe">

The next page is time zone selection. Select your local timezone and click `Continue`.

Now you should be presented with the `Partition disks` page. For ease of expanding the storage space later, if needed, choose `Guided - use entire disk and set up LVM`, then click `Continue`:

<img width="600" alt="Partition disks selection" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/23960ba6-5cde-449d-83a1-7bf538d7a1ac">

Now select the disk to which the OS should be installed, then click `Continue`:

<img width="600" alt="Selecting the hard drive" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/9b666957-9cf5-413c-94d4-1eb17f3dd867">

Next, we'll choose to place `All files into one partition (recommended for new users)`, then click `Continue`:

<img width="600" alt="Place all files in one partition" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/b541d311-cda5-4fbc-a256-0e98d533a6b7">

You'll need to confirm your selection. Click on `Yes` then click `Continue`:

<img width="600" alt="Choose Yes to write changes to disk" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/189003b4-759a-4cd6-a257-1a13c7b5e97d">

You can configure how much space you'd like to allot now. Either enter "max" or take the default and click `Continue`:

<img width="600" alt="Set the allowed space to max" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/7f6d7d89-7e59-43ee-a7a3-db13d0f8252c">

Now confirm that you'd like to write these changes to disk. This is irreversible and all data on the machine will be wiped. Click on `Yes` then click `Continue`:

<img width="600" alt="Confirm write to disk" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/510e011b-eb36-4277-aee7-ea0cf172a31f">

There is no additional media to scan, so click `Continue` on the next screen.

You'll then be asked to choose your country. Do so and click `Continue`.

The next screen asks you to choose a mirror server. This is for operating system updates and other programs. Choosing `deb.debian.org` is a good option, click `Continue`.

If your network currently uses a proxy, now enter the IP address of your proxy server, otherwise click `Continue`.

We don't want to be a part of the package popularity contest, so click `Continue`.

Now on the `Software Selection` page:

* Uncheck
- [ ] Debian desktop environment
- [ ] GNOME
* and Check
- [x] SSH server

Then click `Continue`:

<img width="600" alt="Software selection page" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/64ff32e3-2f9b-4a0c-b274-237f735d83b8">

To install the boot loader to the primary drive, click `Continue`.

Then choose the drive and click Continue:

<img width="600" alt="Choose primary drive for GRUB install" src="https://github.com/mcnc-clovett/nginx_lancache/assets/57356081/6097c926-15bc-4ba3-9e0f-061c97e7bab3">

You've now reached the end of the installer. On the `Finish the installation` page, click `Continue`!

## Conclusion

Once the system reboots, you should be presented with a login prompt. You can log in with the account you created during the installation to ensure you have access. You can also login over SSH by opening a terminal and typing, for example:

```
ssh squirrel@10.1.0.101
```

Now that you have a functioning base operating system, you can proceed with the setup of the caching server.