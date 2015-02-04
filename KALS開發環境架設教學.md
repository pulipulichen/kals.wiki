(上傳圖片可以用New Issue，拖曳到編輯框即可上傳 https://github.com/pulipulichen/kals/issues/new)

這是KALS的基本架構
![](https://cloud.githubusercontent.com/assets/10827741/6017963/fb6547f2-abcd-11e4-8590-5d82e14947ab.png)

1. 先建立GitHub帳號，並請求布丁(pudding@nccu.edu.tw)幫你把帳號加入KALS專案的合作群組中。

建立帳號網址：https://github.com/join

2. 先下載xampp，下載路徑 快速安裝包：xampp-portable-1.8.1.zip 
http://cloud-disk-2013.dlll.nccu.edu.tw/public.php?service=files&t=29b4986d541c968062bbb9cc6e20db0e

3. 解壓縮xampp到 c:\xampp ，此路徑以下簡稱為 [xampp] 

//3.解壓縮xampp，後到github下載kals-master(壓縮包)https://github.com/pulipulichen/kals/archive/master.zip 放到htdocs資料夾，修改資料夾名稱為kals

3. 安裝IDE: NetBeans

3-1. 下載NetBeans & 安裝
– NetBeans IDE 7.4 (Please download All version):
https://netbeans.org/downloads/

– 安裝時需要搭配JDK，如果電腦內沒有安裝的話就需要下載:
http://www.oracle.com/technetwork/java/javase/downloads/jdk-7-netbeans-download-432126.html

3-2. 透過GitHub去clone KALS project，放到 [xampp]/kals 當中
(整個過程請詳看布丁學長該篇http://pulipuli.blogspot.tw/2014/08/gitnetbeansnetbeansgit-clone-git.html)
另外操作說明參考netbean官網關於處理clone https://netbeans.org/kb/docs/ide/git.html#clone

[STEP 1]
輸入網址: https://github.com/pulipulichen/kals.git
User name & User Password: 使用你在GitHub的帳號

[STEP 3]
指定存放到本地端資料夾 [xampp]/kals 

處理後如下但仍是無法running 
![](https://cloud.githubusercontent.com/assets/10827741/6033996/3480e80e-ac58-11e4-9b3f-ec2e4171d65d.png)
![](https://cloud.githubusercontent.com/assets/10827741/6033995/347e3bcc-ac58-11e4-861f-f8182d0ddfd4.png)
![](https://cloud.githubusercontent.com/assets/10827741/6033997/348191fa-ac58-11e4-9e41-ae96e164f1c0.png)
![](https://cloud.githubusercontent.com/assets/10827741/6033998/348468d0-ac58-11e4-9ad5-74ef65bfdec1.png)
![](https://cloud.githubusercontent.com/assets/10827741/6033999/34862fbc-ac58-11e4-8ac2-a1aa91484400.png)
![](https://cloud.githubusercontent.com/assets/10827741/6034000/348fc658-ac58-11e4-9c93-72ff6c84d757.png)


4. 安裝PostgreSQL
http://www.postgresql.org/download/

5. 建立資料庫

5-1. 進入phpPgAdmin
http://localhost/kals/phppgadmin/
點選左邊的 PostgreSQL
登入 kals / password

5-2. 建立資料庫 kals

5-3. 用kals-database.sql匯入到kals資料庫中，以建立table跟view
https://raw.githubusercontent.com/pulipulichen/kals/master/kals-database.sql

作法參考 http://phpmark.blogspot.tw/2010/03/phppgadmin.html
「要匯入資料表可以從 phpPgAdmin 中，點選該資料庫 / SQL 項目來操作新增」

6. 確認以下網址是正常的JavaScript程式碼
http://localhost/kals/web_apps/generic/loader/release

7. 那這個網址就是正常的KALS標註系統
http://localhost/kals/help/config_annotation_scope.html