# My hardware and OS

I like cheap hardware. I'm typing this from a 15' refurbished Acer Chromebook CB5-571-C4G4, which I purchased from Newegg.com 6 months ago for ~ $180. Hardware specs are modest with Intel Celeron 3205U (1.50 GHz), 4 GB Memory and 16 GB SSD. But that has been enough for my development needs so far.

I'm using [Crouton](https://github.com/dnschneid/crouton) to have a Linux shell in my Chrome OS. I'm currently using Debian Stretch distro with Crouton and chroot.

# Software
This section explains how to set up software.

## Vim
```
sudo apt-get install vim
```

Copy file from https://raw.githubusercontent.com/yursha/dot-config/master/.vimrc to `~/.vimrc`.

## Tmux
```
sudo apt-get install tmux
```

## Git
```
sudo apt-get install git
git config --global user.name "Alex Yursha"
git config --global user.email "alexyursha@gmail.com"
```

## SSH
If you don't have SSH keys create them.
```
ssh-keygen
```

If BitBucket or GitHub are not configured to work with your keys add your public key to them.
```
cat ~/.ssh/id_rsa.pub # then copy-paste
```

Verify you can access BitBucket and GitHub.
```
ssh -T git@bitbucket.org
```

Use `ssh-agent` to avoid retyping your password every time.
```
exec ssh-agent bash
ssh-add
```