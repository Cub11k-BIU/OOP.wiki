# Access to BIU Servers
## BIU VPN
Access to BIU servers is provided for the staff and students of the [Faculty of Exact Sciences](https://esc.biu.ac.il). The servers are protected by a VPN.

There are [official instructions in Hebrew](https://support.esc.biu.ac.il/52/), while this section will provide a short summary in English.

1. Obtain your ESC username from Inbar
2. Obtain an MFA one-time code (you probably should've seen these for many of your accounts including Google, Facebook, Microsoft, etc.) using the ESC username
3. Save the code in an authenticator app of your choosing (Google Authenticator, Microsoft Authenticator, etc.)

## Connecting to the BIU server (Planet) via SSH
SSH (Secure Shell) is a network protocol for connecting to remote devices securely. SSH is usually used via a terminal (shell, hence the name). If you want learn more about SSH, you're welcome to [this page](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys).

For our needs, using a plain terminal with raw SSH is rather complicated, so we will make this task easier by using MobaXterm - an application that aims to be a universal tool for connecting to Linux devices from Windows.

> [!NOTE]
> Unfortunately, MobaXterm is Windows-only, so for Linux and macOS users there are alternatives with certain drawbacks, or just raw ssh.

### Windows - MobaXterm
There are [official instructions in Hebrew](https://support.esc.biu.ac.il/357/), while this section will provide a short summary in English.

1. Download MobaXterm (portable edition if you know why, installer edition otherwise) from [here](https://mobaxterm.mobatek.net/download.html) and install it
2. Create a new SSH session, your username is still the one from ESC
3. When you first connect to this session, MobaXterm will ask you if you'd like to store the passwords from the VPN and Planet. It is recommended to indeed store them, this makes every login much easier
4. You are done, you can now login to Planet, copy your files there (you can use drag & drop) and run your code to test if it works on BIU servers

### Linux and macOS - raw SSH
This method is recommended for people who are at least familiar with SSH, as it is much more complicated than MobaXterm when uploading or downloading files to and from BIU servers.
There are [official instructions in Hebrew](https://support.esc.biu.ac.il/649/), while this section will provide a short summary in English.

1. Login command: `ssh -J username@vpn.esc.biu.ac.il:2222 username@planet.cs.biu.ac.il`
2. Upload file: `scp -o ProxyJump=username@vpn.esc.biu.ac.il:2222 username@planet.cs.biu.ac.il:remotefilename localfilename`

### Linux and macOS - Alternatives

- WindTerm
  - Windows, Linux, macOS
  - active development, bugs, performance issues, but overall works
- royalTS
  - Windows, macOS
  - excellent choice for macOS, a bit less user-friendly than MobaXterm for Windows
- xpipe
  - Windows, Linux, macOS
  - great amount of integratioтs with password vaults, etc., still not a seamless login procedure
- Termius
  - Windows, Linux, macOS
  - haven't tested
