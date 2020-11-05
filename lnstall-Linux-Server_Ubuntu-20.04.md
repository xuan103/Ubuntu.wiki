Welcome to the wiki!

![ubuntu](https://github.com/xuan103/Ubuntu/blob/master/ubuntu.png)

* * *
## 目錄

*   [介紹](#ubuntu)
    *   [概述](#overview)

*   [方法](#method)
    *   [下載 Ubuntu 20.04](#download)
    *   [安裝 Ubuntu 20.04](#install)
        *   [1-1. 登入帳號](#login)
        *   [1-2. 安裝系統](#setup)
        *   [1-3. 設定鍵盤](#keyboard)
        *   [1-4. 設定電腦名稱](#localhost)
        *   [1-5. 設定網路卡](#network)
        *   [1-6. 設定 root 密碼](#passwd)
        *   [1-7. 設定時區](#time)
        *   [1-8. 設定 proxy 與 ntp](#proxy)
        *   [1-9. 設定 alpine repository 與 ssh server ](#url)
        *   [1-a. 安裝 alpine 到硬碟中](#disk)
        *   [1-b. 重新開機](#reboot)

    *   [使用 Ubuntu 20.04](#use)
        *   [2-1. 使用 root 帳號](#uselogin)
        *   [2-2. 建立使用著帳號](#adduser)
        *   [2-3. 測試網路](#ipaddr)
        *   [2-4. 嘗試遠端連線稱](#ssh)
        *   [2-5. 安裝 nano](#nano)
        *   [2-6. 設定固定 ip](#dhcp)
        *   [2-7. 設定 dns server](#dns)

*   [參考文件](#references)

* * *

<h1 id="alpine">介紹</h1> 

<h2 id="overview">概述</h2> 

Alpine Linux 是基於 musl libc 和  busybox 及 apk 的輕量級 Linux 發行版。

* 以下將使用虛擬機安裝 Alpine。<br /> <br />


<h1 id="method">方法</h1> 

<h2 id="download">下載 Alpine</h2>

於 “Download” 下載符合安裝硬體設備，此下載 “STANDARD” 的 “x86_64”，如下圖。

* Alpine 官網 : https://alpinelinux.org/downloads/

![download](https://github.com/xuan103/alpine_install/blob/master/download.png)

<br />

<h2 id="install">安裝 Alpine</h2> 

<h3 id="login">1-1. 登入帳號</h3>

* Alpine 開機後，預設的登入帳號為 `root` ，而且沒有密碼。

![login](https://github.com/xuan103/alpine_install/blob/master/1-1-login.png)

輸入： `root` <br />

<h3 id="setup">1-2. 安裝系統</h3>

* 使用 Alpine 預設命令來安裝系統。

![setup](https://github.com/xuan103/alpine_install/blob/master/1-2-setup.png)

輸入： `setup-alpine` <br />

* 安裝過程使用問答方式，若回答想要反悔，只能透過 `Ctrl + C` 重來。
* 若問答看到 `[abc]` ，`abc` 則代表預設的答案。<br />

<h3 id="keyboard">1-3. 設定鍵盤</h3>

![keyboard](https://github.com/xuan103/alpine_install/blob/master/1-3-keyboard.png)

輸入1： `tw` <br />

輸入2： `tw` <br />

* `tw` 表示 `taiwan` 。

<h3 id="localhost">1-4. 設定電腦名稱</h3>

![localhost](https://github.com/xuan103/alpine_install/blob/master/1-4-localhost.png)

* 此為範例。

輸入： `test` <br />

<h3 id="network">1-5. 設定網路卡</h3>

![network](https://github.com/xuan103/alpine_install/blob/master/1-5-network.png)

* 使用預設 `enter鍵` * 3 <br />

<h3 id="passwd">1-6. 設定 root 密碼</h3>

![passwd](https://github.com/xuan103/alpine_install/blob/master/1-6-passwd.png)

* 此為範例。

輸入1： `root` <br />

輸入2： `root` <br />

<h3 id="time">1-7. 設定時區</h3>

![time](https://github.com/xuan103/alpine_install/blob/master/1-7-time.png)

* 依據所在地及其首都。

* 開頭字母必須為大寫！ <br />

輸入1： `Asia` <br />

輸入2： `Taipei` <br />

<h3 id="proxy">1-8. 設定 proxy 與 ntp </h3>

![proxy](https://github.com/xuan103/alpine_install/blob/master/1-8-proxy.png)

* 使用預設 `enter鍵` * 2 <br />

<h3 id="url">1-9. 設定 `alpine repository` 與 `ssh server`</h3>

* 注意，若網路沒有通， repository 會找不到

![url](https://github.com/xuan103/alpine_install/blob/master/1-9-url.png)

輸入1： `37` <br />

輸入2： 使用預設 `enter鍵` <br />

<h3 id="disk">1-a. 安裝 `alpine` 到硬碟中</h3>

![disk](https://github.com/xuan103/alpine_install/blob/master/1-a-disk.png)

* 查看上一行 disk 有哪些？ 選擇要安裝的硬碟。

* 此為範例。

輸入： `sda` <br />

<h3 id="reboot">1-b. 重新開機</h3>

![reboot](https://github.com/xuan103/alpine_install/blob/master/1-b-reboot.png)

* 安裝至硬碟後須重新開機，並退出 iso 。

輸入： `reboot` <br />

<h2 id="use">使用 Alpine</h2>

<h3 id="uselogin">2-1. 使用 root 帳號</h3>

![uselogin](https://github.com/xuan103/alpine_install/blob/master/2-1-use-login.png)

* 使用剛才設定的密碼登入。

輸入1： `root` <br />

輸入2： `root` <br />

<h3 id="adduser">2-2. 建立使用著帳號</h3>

* 主要是讓 alpine 可以透過 ssh 遠端連線。

* 因為安全性問題，root 帳號不宜開啟 ssh。

![adduser](https://github.com/xuan103/alpine_install/blob/master/2-2-adduser.png)

* 設定使用著帳號及密碼。

* 此為範例。

輸入1： `adduser zhuang ` <br />

輸入2： `123` <br />

輸入3： `123` <br />

* `adduser` 為建立使用著命令，`zhuang`為使用著名稱。

<h3 id="ipaddr">2-3. 測試網路</h3>

![ipaddr](https://github.com/xuan103/alpine_install/blob/master/2-3-ipaddr.png)

輸入： `ip addr` <br />

* `ip addr`為尋找 ip 命令。

* 使用 `ping -c 4 8.8.8.8` 測試網路是否有通。<br />
（ `-c 4` 為 ping 四次即停止，`8.8.8.8` 為 google ip。）

<h3 id="ssh">2-4. 嘗試遠端連線</h3>

![ssh](https://github.com/xuan103/alpine_install/blob/master/2-4-ssh.png)

輸入1： `ssh zhuang@172.16.48.129`

輸入密碼： `123`

* 當第一次遠端連線時會詢問是否要連接 `yes` 後即成功連線， `No` 即取消遠端。

<h3 id="nano">2-5. 安裝 nano</h3>

![nano](https://github.com/xuan103/alpine_install/blob/master/2-5-nano.png)

輸入1： `apk update` <br />

輸入2： `apk add nano` <br />

* `apk update` 用來取得遠端更新伺服器的套件檔案清單。

* `apk add ` 為 alpine 安裝指令。

<h3 id="dhcp">2-6. 設定固定 ip</h3>

![dhcp](https://github.com/xuan103/alpine_install/blob/master/2-6-dhcp.png)

輸入： `nano /etc/network/interfaces`

    auto lo
    iface lo inet loopback

    auto eth0
    iface eth0 inet static
        address 192.168.1.100
        netmask 255.255.255.0
        gateway 192.168.1.254
    
<h3 id="dns">2-7. 設定 dns server</h3>

![dns](https://github.com/xuan103/alpine_install/blob/master/2-7-dns.png)

輸入： `nano /etc/resolv.conf`

    nameserver 168.95.1.1
    nameserver 8.8.8.8

*  `168.95.1.1` 為中華電信 ip 位址。
*  `8.8.8.8` 為 google ip 位址。

<h2 id="references">參考文件</h2>

- https://www.linuxtechi.com/ubuntu-20-04-lts-server-installation-guide/