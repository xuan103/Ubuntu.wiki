Welcome to the wiki!

![ubuntu](https://github.com/xuan103/Ubuntu/blob/master/ubuntu.png)

* * *
## 目錄

*   [介紹](#ubuntu)
    *   [概述](#overview)

*   [方法](#method)

    *   [使用 ubuntu](#use)
        *   [2-1. 測試網路](#ipaddr)
        *   [2-2. 嘗試遠端連線稱](#ssh)
        *   [2-3. 設定固定 ip](#dhcp)

*   [參考文件](#references)

* * *
<h2 id="use">使用 ubuntu</h2>

<h3 id="uselogin">2-1. 使用 root 帳號</h3>

 ![uselogin](https://github.com/xuan103/alpine_install/blob/master/2-1-use-login.png)

* 使用之前設定的密碼登入。


<h3 id="ipaddr">2-2. 測試網路</h3>

![ipaddr](https://github.com/xuan103/alpine_install/blob/master/2-3-ipaddr.png)

輸入： `ip addr show` <br />

* `ip addr show`為列出所有 ip 的命令。

* 使用 `ping -c 4 8.8.8.8` 測試網路是否有通。<br />
（ `-c 4` 為 ping 四次即停止，`8.8.8.8` 為 google ip。）

<h3 id="ssh">2-3. 嘗試遠端連線</h3>

![ssh](https://github.com/xuan103/alpine_install/blob/master/2-4-ssh.png)

輸入1： `ssh ubuntu@192.168.2.132`

輸入密碼： `***`

* 當第一次遠端連線時會詢問是否要連接 `yes` 後即成功連線， `No` 即取消遠端。


<h3 id="dhcp">2-4. 設定固定 ip</h3>

![dhcp](https://github.com/xuan103/alpine_install/blob/master/2-6-dhcp.png)

輸入： `sudo nano /etc/netplan/ ” tab鍵 ” (.yaml檔)`

    network:
      version: 2
      renderer: NetworkManager
      ethernets:
        ens33:
          addresses: [192.168.1.140/24]
          gateway4: 192.168.1.254
          nameservers:
            addresses: [8.8.8.8]
          dhcp: no
    
讀取設定

![dhcp](https://github.com/xuan103/alpine_install/blob/master/2-6-dhcp.png)

輸入： `sudo netplan try `

* 這個命令執行後會檢查設定檔格式, 如果正確會告知 `ENTER鍵` 後套用新設定, 否則 `120秒` 後將還原設定.


<h2 id="references">參考文件</h2>

- https://wiki.alpinelinux.org/wiki/Alpine_setup_scripts
