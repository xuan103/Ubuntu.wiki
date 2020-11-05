Welcome to the wiki!

* * * 
## 目錄

*   [系統更新指令](#update)

    *   [1. 取得套件檔案清單](#one)

    *   [2. 更新套件](#two)

    *   [3. 清除更新安裝檔案](#three)

    *   [4. 新增套件](#four)

    *   [5.  清除畫面](#five)

* * *

<h1 id="update">系統更新指令</h1> 

> 前提是 Linux 要連上網路，以及取得 root 權限，以下 sudo 指令就是用來取得 root 權限的!

<h2 id="one">1. 取得套件檔案清單</h2> 

輸入： `sudo apt update -y` 

* 用來取得遠端更新伺服器的套件檔案清單。

​<h2 id="two">2. 更新套件</h2> 

輸入： `sudo apt dist-upgrade -y` 

輸入： `sudo apt upgrade -y` 

* upgrade: 系統將現有的 Package 升級, 如果有相依性的問題, 而此相依性需要安裝其它新的 Package 或影響到其它 Package 的相依性時, 此 Package 就不會被升級, 會保留下來.

* dist-upgrade: 可以聰明的解決相依性的問題, 如果有相依性問題, 需要`安裝/移除`新的 Package, 就會試著去`安裝/移除`它. 

    (所以通常這個會被認為是有點風險的升級) 

<h2 id="three">3. 清除更新安裝檔案</h2> 

輸入： `sudo apt-get clean`

* 清除更新時所下載回來的更新 (安裝) 檔案。

​<h2 id="four">4.  新增套件</h2>

輸入： `sudo apt install tree -y` 

<h2 id="five">5.  清除畫面</h2>

輸入： `clear`