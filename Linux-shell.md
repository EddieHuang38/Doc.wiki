# Shell command

<pre>
mknod /dev/mmcblk0 b 179 0

==> 查檔案 size
du -sh

==>
pushd .
popd

==>
type ls	(列出ls是外部指令或內部指令)

==> tee
armq make | tee ~/test.log | more  
make 2>&1 | tee build.log

==> tar.bz  
tar jxvf u-boot1.1.6.tar.bz2  
==> tar.xz  
tar Jxvf u-boot1.1.6.tar.xz  

</pre>

### grep
* grep -n pattern file  
* grep -n -r main_loop *		=> -n: show line, -r: recursive  
* grep -n -r --include=*.c main_loop .  
* grep -nr --include=Android.mk --exclude-dir=device libstagefright 
* grep -i pattern files ：不區分大小寫地搜索。默認情況區分大小寫

### find
find $HOME -print  
- List all files (and subdirectory) in your home directory

find . -follow -name dmx_api.c -print  
- Include soft-link

find /work -name chapter1 -print  
- List all files named chapter1 in the /work directory
	
find /work -name 'memo*' -user ann -print  
- List all files beginning with memo owned by ann

find . -name '*.sav' -exec rm -f {} \;	

##### 查詢檔案名稱 (不區分大小寫)
find /etc -iname 'Network'

### awk

### sed
sed -i => in-place edie
-> delete string in files
sed '/pattern to match/d' ./infile

==> shutdown
sudo shutdown -h now

### Network
<pre>
route add -net 10.1.1.0 netmask 255.255.255.0 gw 10.1.1.2 dev eth0

mount -t nfs 192.168.0.32:/nfsroot /mnt

/etc/xinet.d/telnet
             tftp
service nfs start
service nfs restart

ifconfig eth0 hw ether 00:xx:xx:xx:xx:xx
</pre>

#### sudo
相對於 su 需要瞭解新切換的使用者密碼 (常常是需要 root 的密碼)，sudo 的執行則僅需要自己的密碼即可！ 甚至可以設定不需要密碼即可執行 sudo 呢！由於 sudo 可以讓你以其他用戶的身份執行指令 (通常是使用 root 的身份來執行指令)，因此並非所有人都能夠執行 sudo ， 而是僅有規範到 /etc/sudoers 內的用戶才能夠執行 sudo 這個指令

#### command
<pre>
#!/bin/sh

對 script debug
	sh -x script_filename
	
在背景執行
	command &
	
連續執行多個指令
	command ; command
	
只在指令執行成功時進行下一個指令
	command1 && command2
	
只在指令失敗時進行下一個指令
	command1 || command2	

expect -c expect command

將指令執行結果變成別的指令輸入 (pipe)
	command1 | command2
</pre>