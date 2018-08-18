# Shell command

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

==> grep
grep -n pattern file
grep -n -r main_loop *		=> -n: show line, -r: recursive
grep -n -r --include=*.c main_loop .

grep -nr --include=Android.mk --exclude-dir=device libstagefright 
grep -i pattern files ：不區分大小寫地搜索。默認情況區分大小寫

==> find
List all files (and subdirectory) in your home directory
	find $HOME -print	
	
Include soft-link
    find . -follow -name dmx_api.c -print	
	
List all files named chapter1 in the /work directory
	find /work -name chapter1 -print
	
List all files beginning with memo owned by ann	
	find /work -name 'memo*' -user ann -print
	
find . -name '*.sav' -exec rm -f {} \;	

查詢檔案名稱 (不區分大小寫)
  find /etc -iname 'Network'

==> awk

==> sed
sed -i => in-place edie
-> delete string in files
sed '/pattern to match/d' ./infile

==> shutdown
sudo shutdown -h now

## Network

route add -net 10.1.1.0 netmask 255.255.255.0 gw 10.1.1.2 dev eth0

mount -t nfs 192.168.0.32:/nfsroot /mnt

/etc/xinet.d/telnet
             tftp
service nfs start
service nfs restart

ifconfig eth0 hw ether 00:xx:xx:xx:xx:xx

