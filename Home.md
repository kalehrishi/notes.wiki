**Make sure you have 64 bit operating system.**

**Installing cygwin, zsh, oh my cygwin**

http://192.168.0.100/vagrant/
Install first mirror:
![image](https://cloud.githubusercontent.com/assets/517439/6061639/5e2203f6-ad6f-11e4-9912-22580d6f92a1.png)

While installing select these packages:

wget

![image](https://cloud.githubusercontent.com/assets/517439/6061670/942e3ffa-ad6f-11e4-9ac8-e234364bb873.png)

zsh 

![image](https://cloud.githubusercontent.com/assets/517439/6061699/c235c9c2-ad6f-11e4-8ee2-c6e63adc68d9.png)

curl 

![image](https://cloud.githubusercontent.com/assets/517439/6061706/d8eb7bbc-ad6f-11e4-877b-24be5742e584.png)

git 

![image](https://cloud.githubusercontent.com/assets/517439/6061710/e90af982-ad6f-11e4-93fe-993d889d1c99.png)

tree 

![image](https://cloud.githubusercontent.com/assets/517439/6061718/f9e9ad98-ad6f-11e4-9ac5-c3ef8fc8995a.png)

openssh

![image](https://cloud.githubusercontent.com/assets/517439/6061747/44713e6c-ad70-11e4-8081-19bd395e1bcb.png)

Set nice font and text size. 
![image](https://cloud.githubusercontent.com/assets/517439/6061957/14468fec-ad72-11e4-90ad-a96724ca607d.png)


After completion of setup open shell and type following command.

```bash
mkpasswd >/etc/passwd
```

**Install oh-my-cygwin**

https://github.com/haithembelhaj/oh-my-cygwin

Run following commands one by one.

```bash
git clone https://github.com/robbyrussell/oh-my-zsh.git ~/.oh-my-zsh
[[ ! -e /etc/zshenv ]] && echo export PATH=/usr/bin:\$PATH > /etc/zshenv
install --backup ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc
sed -i "s/$USER\:\/bin\/bash/$USER\:\/bin\/zsh/g" /etc/passwd
/usr/bin/env zsh
```
**changes to `.zshrc`**
open zsh resource file in sublime. Its path is like `C:\cygwin64\home\UserName\.zshrc`

comment this line:

```bash
#ZSH_THEME="robbyrussell"
```
add this line:

```bash
export ZSH_THEME="fino"
```
find and modify line like this:

```bash
plugins=(git)
```
to:

```bash
plugins=(git z vagrant)
```
You can play with themes and plugins you like.

**Done**


**Install vagrant and virtualbox**
http://192.168.0.100/vagrant/

Download and install vagrant and virtual box from server.

Accept to install network driver

![image](https://cloud.githubusercontent.com/assets/517439/6062220/01c4c710-ad74-11e4-9fc3-f11982ef3857.png)

After installing vagrant it will ask to restart PC.

**Enabling Virtulization**

If Virtulization is not enabled on your machine you have to enable it from BIOS.
It might be different for your computer's BIOS vendor and version. This is general help article. 
http://helpdeskgeek.com/how-to/enable-virtualization-in-the-bios/

![virt_bios](https://cloud.githubusercontent.com/assets/517439/9376009/053010f8-4725-11e5-9e19-1c9c1cca4d39.gif)

Now you can use vagrant:

**Initialize box**
```bash
vagrant box add debian75-x64-11 http://192.168.0.100/vagrant/debian75-x64-11.box
```

**Start virtual box**
```bash
vagrant init debian75-x64-11
```



```bash
vagrant up
```

**Connect to box**
```bash
vagrant ssh
```

```bash
vagrant destroy
```

How to use Jenkins?


database schema change