
KASLR

scripts/kconfig/merge_config.sh

bionic/libc/kernel/README.txt

//---------------------------------------------------------------
&&&& addr2line debug
//---------------------------------------------------------------
addr2line -Cfe lk 0x41e177fb => LK contain debug symbol

//---------------------------------------------------------------
//---------------------------------------------------------------
Security mitigations in Android Kernel
CONFIG_HARDENED_USERCOPY=y	Hardened usercopy
CONFIG_ARM64_SW_TTBR0_PAN=y	PAN emulation - arm64
CONFIG_CPU_SW_DOMAIN_PAN=y	PAN emulation - arm
CONFIG_RANDOMIZE_BASE=y		KASLR - 4.4 and later kernels
CONFIG_CC_STACKPROTECTOR_STRONG=y	 
CONFIG_DEBUG_RODATA=y		(or CONFIG_STRICT_KERNEL_RWX=y )

//---------------------------------------------------------------
&&&& Linux study
//---------------------------------------------------------------
J:\linux\upstream-4.2\mediatek\Documentation\stable_kernel_rules.txt
https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/Documentation/usb/chipidea.txt
http://lxr.free-electrons.com/source/Documentation/thermal/cpu-cooling-api.txt

==> zram
documentation/blockdev/zram.txt

==> ftrace
Documentation/trace/ftrace.txt
ftrace-design.tt
kernel/trace/ftrace.c

==> kasan
  Documentation/kasan.txt

==> kbuild
  Documentation/kbuild/*
  Documentation/kbuild/modules.txt => build modules

==> seccomp
==> sysctl

==> Component framework
drivers/base/component.c

==> nvmem
http://lists.infradead.org/pipermail/linux-arm-kernel/2015-July/356176.html

Pi-cheng CPU Mux patch vs. regmap

http://wiki/display/Box/Tablet+internal+tools
  -> ftrace

==> IPBase
http://wiki.mediatek.inc/display/ALPS/IP+base+Guideline

==> Suspend Interrupt
./Documentation/power/suspend-and-interrupts.txt

==> cgroups, device mapper
Documentation/cgroups

==> configfs
/Documentation/filesystems/configfs/configfs.txt

==> QEMU

cpu_to_le32
iowrite32_rep() 

==> RCU
  Documentation/RCU, checklist.txt, listRCU.txt, whatisRCU.txt
rcu_read_lock();

==> Lockdep
lockdep
  Documentation/locking/lockdep-design.txt
  Documentation/RCU/lockdep-splat.txt
  Documentation/RCU/lockdep.txt
  Documentation/lockup-watchdogs.txt

==> Timers
Documentation/timers

==> scheduler
Documentation/scheduler/sched-design-CFS.txt

==> hotplug
Documentation/cpu-hotplug.txt

==> device tree overlay
Documentation/devicetree/overlay-notes.txt
  
==> Linux 版本

// EAS
https://lkml.org/lkml/2015/7/7/754
https://lkml.org/lkml/2015/8/19/419

==> thermal_zone

//---------------------------------------------------------------
&&&& Memo
//---------------------------------------------------------------
Variable:
 "" => 引號內的特殊字元如 $ 等，可以保有原本的特性
 '' => 單引號內的特殊字元則僅為一般字元 (純文字)
 `` => 在 ` 之內的指令將會被先執行，而其執行出來的結果將做為外部的輸入資訊

//---------------------------------------------------------------
&&&& Thread priority
//---------------------------------------------------------------
RR thread -> set priority
Non RR thread -> set nice value +- 20
      priority 會根據 scheulder 給的值而調整

ps -p -t

//---------------------------------------------------------------------
&&&& Disable time log
//---------------------------------------------------------------------
uboot:
addboot printk.time=0
saveenv

cat 1 > /sys/module/printk/parameters/time

//---------------------------------------------------------------------
&&&& Disable printk
//---------------------------------------------------------------------
Disable printk output to console in Linux
It would be nice if you could limit printk and syslog output to just one virtual console.
Here is how to disable it to all consoles:

echo "4 1 1 7" > /proc/sys/kernel/printk

echo 0 > /proc/sys/kernel/printk

//---------------------------------------------------------------------
&&&& Kernel Config
//---------------------------------------------------------------------
mt5369_defconfig
oldconfig
menuconfig

@echo  '  oldconfig	  - Update current config utilising a provided .config as base'
@echo  '  defconfig	  - New config with default from ARCH supplied defconfig'

一直以?make oldconfig的作用是?利用?前的.config覆?defconfig，?而使下次?行make config/menuconfig?的缺省?置成??前.config的?置，今天??是???，需要澄清：

1. 如果.config不存在，?行make config/menuconfig?的缺省?置由固化在各?Kconfig文件中各?目的缺省值?定。
2. 如果.config存在，?行make config/menuconfig?的缺省?置即是?前.config的?置，若??置?行了修改,.config?被更新。
3. arch/arm/defconfig是一?缺省的配置文件，make defconfig??根据??文件生成?前的.config。
4. arch/arm/configs文件?中有?多命名?xxx_defconfig的配置文件，如果?行make xxx_defconfig，?前.config文件?由xxx_defconfig文件生成。
5. make oldconfig的作用是?份?前.config文件?.config.old，如若make config/menuconfig?置不?可用于恢复先前的.config。

再來就可以開始執行 " make menuconfig " 了，不過筆者比較懶，不想從頭到尾再編一次，
所以我會拿之前在編譯 2.6.5 核心時所產生的 .config 來作為範本，
然後再執行 " make oldconfig "，請看以下的說明：

1.把之前編譯核心時的那個.config 複製到新核心的原始碼目錄下
2. make oldconfig 會以 .config 檔案作為現在這個核心的設定範本

執行 " make oldconfig " 時，由於新舊核心的選項並不完全相同，所以在執行過程只要遇到的是新的選項，
就會詢問您這個新項目是要編入核心 (y)、編成模組 (m) 還是不選擇 (n)，當然您也可以直接按下 Enter 
鍵來採用預設值，要是遇到不是很清楚的項目，則可輸入 " ? " 來尋求幫忙。

//-----------------------------------------------------------------------------
&&&& ulimit - How to enable core dump for debugging
//-----------------------------------------------------------------------------
To enable core dump, please enter the following command at shell.
ulimit -c unlimited

To check current setting:
ulimit -a

E.g.
core file size        (blocks, -c) unlimited
data seg size         (kbytes, -d) unlimited
file size             (blocks, -f) unlimited
max locked memory     (kbytes, -l) 32
max memory size       (kbytes, -m) unlimited
open files                    (-n) 1024
pipe size          (512 bytes, -p) 8
stack size            (kbytes, -s) 8192
cpu time             (seconds, -t) unlimited
max user processes            (-u) 1024
virtual memory        (kbytes, -v) unlimited

//---------------------------------------------------------------------
&&&& Function caller in linux kernel
//---------------------------------------------------------------------
printk("Caller is %pS\n", __builtin_return_address(0));

//---------------------------------------------------------------
&&&& 20110415 - BinUtil
//---------------------------------------------------------------
as
addr2line
ar
ld
nm: display symbol
objcopy: 
objdump: display information from object files, symbol, assembly code
ranlib
readelf
size
strings
strip

grep obj

armv6z-mediatek442_001_vfp-linux-gnueabi-nm
armv6z-mediatek442_001_vfp-linux-gnueabi-nm libmw_if2.so | grep g_aui1_lsb_odd_parity_tbl

cd mt5395_atsc_linux/output/debug/
armv6z-mediatek442_001_vfp-linux-gnueabi-objdump -xd libmw_if2.so |less
armv6z-mediatek442_001_vfp-linux-gnueabi-objdump -xD libmw_if2.so |less
armv6z-mediatek442_001_vfp-linux-gnueabi-objdump -Xd libmw_if2.so |less
armv6z-mediatek442_001_vfp-linux-gnueabi-objdump -xd libmw_if2.so |less

objdump -t vmlinux | less  => symbol
objdump -d vmlinux | less  => assembly code

// Disassembly 
armv6z-mediatek442_001_vfp-linux-gnueabi-objdump -D libmw_if2.so |less

// List function/variable in address order
/mtkoss/gnuarm/vfp_4.5.1_2.6.27_arm11-rhel4/i686/bin/armv6z-mediatek451_001_vfp-linux-gnueabi-nm -n mt5389_eu_verf_dbg

/*********************************************************************/
/*********************************************************************/
//---------------------------------------------------------------------
&&&& Shell command
//---------------------------------------------------------------------
# mknod /dev/mmcblk0 b 179 0

==> 查檔案 size
du -sh

==>
pushd .
popd

# type ls	(列出ls是外部指令或內部指令)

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

route add -net 10.1.1.0 netmask 255.255.255.0 gw 10.1.1.2 dev eth0

/---------------------------------------------------------------------
&&&& sudo
//---------------------------------------------------------------------
相對於 su 需要瞭解新切換的使用者密碼 (常常是需要 root 的密碼)， 
sudo 的執行則僅需要自己的密碼即可！ 甚至可以設定不需要密碼即可執行 sudo 呢！
由於 sudo 可以讓你以其他用戶的身份執行指令 (通常是使用 root 的身份來執行指令)，
因此並非所有人都能夠執行 sudo ， 而是僅有規範到 /etc/sudoers 內的用戶才能夠執行 sudo 這個指令

//---------------------------------------------------------------------
&&&& flush memory cache
//---------------------------------------------------------------------
echo 3 > /proc/sys/vm/drop_caches

drop_caches
-----------

Writing to this will cause the kernel to drop clean caches, dentries and
inodes from memory, causing that memory to become free.

To free pagecache:
	echo 1 > /proc/sys/vm/drop_caches
To free dentries and inodes:
	echo 2 > /proc/sys/vm/drop_caches
To free pagecache, dentries and inodes:
	echo 3 > /proc/sys/vm/drop_caches

As this is a non-destructive operation and dirty objects are not freeable, the
user should run `sync' first.

//---------------------------------------------------------------------
//---------------------------------------------------------------------
Target: (busybox ramdisk)
	tftp -r uRamdisk -g 10.0.0.1

Target ftp root: /root
Host: wget ftp://eddie:ananmybaby@10.0.0.1/uRamdisk

ncftpget -u root -p ' ' ftp://10.0.0.2/ramdisk.gz
ncftpput –u root –p ‘ ‘ 10.0.0.2 ./ ramdisk.gz

//-----------------------------------------------------------------------------
&&&& diff & patch
//-----------------------------------------------------------------------------
diff -Naur old new > test.patch
patch -pN < patch_file
	patch -p1 < patch_file

diff就如其名，是一個找出不同的工具。它可以比較兩個檔案或者兩個目錄下的檔案。

diff的最簡單的用法如下：

diff file1 file2

例如：

diff ESDMain.java ESDMain.new.java

這個指令可能有以下輸出…

545c545
< System.out.println("added");
---
> logger.info("added");
548c548,549
< System.out.println("not added");
---
> // popup error details
> logger.info("not added");

以<為首是舊檔案的程式碼，而以>為首則是新檔案的程式碼。
其中548c548,549表示548行的code被換為548和549行。

diff也可以讓我們記錄兩個版本的source directory的分別，並制作成patch讓其他有舊版源碼的人可以簡單
地更新源碼。很多時在Linux或者其他open source的討論區人們自制更新時也會用patch的方式上傳，因為同
一個檔案可能被多人同時更改，使用patch可以減少變更衝突的機會，也同時清楚顯示了更新的地方。

要制作patch可用如下指令：

diff -ruN src-1.0 src-1.1

這裏的r是recursive，u是顯示出上下三行共通的程式碼以方便開發人員找出更新的地方，
N則是把新增的檔案也記錄。看看這個patch檔案會給你一些概念。

有了patch檔當然也需要知道patch程式的用法：

patch -p1 < ..\patch.txt

這裏的-p1是指patch中記錄的第一個directory略去，而<則是將patch.txt的內容輸入到patch指令中。
執行指令後如無錯誤畫面會顯示出每個被更新的檔案，如果有衝突它會顯示警告，
將同樣的patch執行兩次則可以將patch回復。

這裏只是簡介了這兩個程式的其中一些用法，想更加了解它們你需要執行diff –help或patch –help。

當然，如果你的開發隊伍己有一些完善的版本管理系統那大可以不用人手diff和patch，
但如果只是自己一丁友或者圍內幾個人幹，那每晚也制作一個版本記錄會是一個好點子。
這樣不單可以讓可能發生的錯誤輕易地回復，也可以讓開發者清楚源碼的更新

//---------------------------------------------------------------------
    Network
//---------------------------------------------------------------------
mount -t nfs 192.168.0.32:/nfsroot /mnt

/etc/xinet.d/telnet
             tftp
service nfs start
service nfs restart

ifconfig eth0 hw ether 00:xx:xx:xx:xx:xx

//-----------------------------------------------------------------------------
&&&& GCC
//-----------------------------------------------------------------------------
gcc --v
binutils => as –v
glib 

gcc count.c => produce a.out
gcc -o count count.c => produce executeable file count
gcc -c count.c => only compilation to count.o
gcc -S 
gcc -E count.c => show precompile result to standard output
gcc -g
gcc -I/usr/include test.c	(-Idirname)
gcc -L/lib test.c	(-Ldirname)
gcc -lm test.c	(-lLibname  libm.a)

ld-linux.so.X => program loader, use this loader to load other library

lib + libname + type + version
libX11.so.6

/etc/ld.so.conf => libaray 路徑設定檔
ldconfig => determine run time link bindings

ldd /bin/ls => print shared library dependencies

Library可分成三種，static、shared與dynamically loaded。
Linux library: Most locate at /usr/lib and /lib
1. static library => libXXX.a
2. shared library => libXXX.so
3. dynamic library

1. Static libraries

Static 程式庫用於靜態連結，簡單講是把一堆object檔用ar(archiver)包裝集合起來，檔名以 `.a' 結尾。優點是執行效能
通常會比後兩者快，而且因為是靜態連結，所以不易發生執行時找不到library或版本錯置而
無法執行的問題。缺點則是檔案較大，維護度較低；例如library如果發現bug需要更新，那麼就必須重新連結執行檔。

1.1 編譯

編譯方式很簡單，先例用 `-c' 編出 object 檔，再用 ar 包起來即可。

____ hello.c ____
#include 
void hello(){ printf("Hello "); }

____ world.c ____
#include 
void world(){ printf("world."); }

____ mylib.h ____
void hello();
void world();

$ gcc -c hello.c world.c /* 編出 hello.o 與 world.o */
$ ar rcs libmylib.a hello.o world.o /* 包成 limylib.a */

這樣就可以建出一個檔名為 libmylib.a 的檔。輸出的檔名其實沒有硬性規定，
但如果想要配合 gcc 的 '-l' 參數來連結，一定要以 `lib' 開頭，中間是你要
的library名稱，然後緊接著 `.a' 結尾。

1.2 使用

____ main.c ____
#include "mylib.h"
int main() {
hello();
world();
}

使用上就像與一般的 object 檔連結沒有差別。

$ gcc main.c libmylib.a

也可以配合 gcc 的 `-l' 參數使用

$ gcc main.c -L. -lmylib

`-Ldir' 參數用來指定要搜尋程式庫的目錄，`.' 表示搜尋現在所在的目錄。
通常預設會搜 /usr/lib 或 /lib 等目錄。
`-llibrary' 參數用來指定要連結的程式庫 ，'mylib' 表示要與mylib進行連結
，他會搜尋library名稱前加`lib'後接`.a'的檔案來連結。

$ ./a.out
Hello world.


2. Shared libraries

Shared library 會在程式執行起始時才被自動載入。因為程式庫與執行檔
是分離的，所以維護彈性較好。有兩點要注意，shared library是在程式起始
時就要被載入，而不是執行中用到才載入，而且在連結階段需要有該程式庫
才能進行連結。

首先有一些名詞要弄懂，soname、real name與linker name。

soname 用來表示是一個特定 library 的名稱，像是 libmylib.so.1 。
前面以 `lib' 開頭，接著是該 library 的名稱，然後是 `.so' ，接著
是版號，用來表名他的介面；如果介面改變時，就會增加版號來維護相容度。

real name 是實際放有library程式的檔案名稱，後面會再加上 minor 版號與
release 版號，像是 libmylib.so.1.0.0 。

一般來說，版號的改變規則是(印象中在 APress-Difinitive Guide to GCC中有
提到，但目前手邊沒這本書)，最尾碼的release版號用於程式內容的修正，
介面完全沒有改變。中間的minor用於有新增加介面，但相舊介面沒改變，所以
與舊版本相容。最前面的version版號用於原介面有移除或改變，與舊版不相容
時。

linker name是用於連結時的名稱，是不含版號的 soname ，如: libmylib.so。
通常 linker name與 real name是用 ln 指到對應的 real name ，用來提供
彈性與維護性。


2.1 編譯
shared library的製作過程較複雜。

$ gcc -c -fPIC hello.c world.c

編譯時要加上 -fPIC 用來產生 position-independent code。也可以用 -fpic
參數。 (不太清楚差異，只知道 -fPIC 較通用於不同平台，但產生的code較大
，而且編譯速度較慢)。

$ gcc -shared -Wl,-soname,libmylib.so.1 -o libmylib.so.1.0.0 \
hello.o world.o

-shared 表示要編譯成 shared library
-Wl 用於參遞參數給linker，因此-soname與libmylib.so.1會被傳給linker處理。
-soname用來指名 soname 為 limylib.so.1
library會被輸出成libmylib.so.1.0.0 (也就是real name)

若不指定 soname 的話，在編譯結連後的執行檔會以連時的library檔名為
soname，並載入他。否則是載入soname指定的library檔案。

可以利用 objdump 來看 library 的 soname。

$ objdump -p libmylib.so | grep SONAME
SONAME libmylib.so.1

若不指名-soname參數的話，則library不會有這個欄位資料。

在編譯後再用 ln 來建立 soname 與 linker name 兩個檔案。
$ ln -s libmylib.so.1.0.0 libmylib.so
$ ln -s libmylib.so.1.0.0 libmylib.so.1


2.2 使用

與使用 static library 同。

$ gcc main.c libmylib.so

以上直接指定與 libmylib.so 連結。

或用

$ gcc main.c -L. -lmylib

linker會搜尋 libmylib.so 來進行連結。

如果目錄下同時有static與shared library的話，會以shared為主。
使用 -static 參數可以避免使用shared連結。

$ gcc main.c -static -L. -lmylib

此時可以用 ldd 看編譯出的執行檔與shared程式庫的相依性
$ldd a.out
linux-gate.so.1 => (0xffffe000)
libmylib.so.1 => not found
libc.so.6 => /lib/libc.so.6 (0xb7dd6000)
/lib/ld-linux.so.2 (0xb7f07000)
輸出結果顯示出該執行檔需要 libmylib.so.1 這個shared library。
會顯示 not found 因為沒指定該library所在的目錄，所找不到該library。

因為編譯時有指定-soname參數為 libmylib.so.1 的關係，所以該執行檔會
載入libmylib.so.1。否則以libmylib.so連結，執行檔則會變成要求載入
libmylib.so

$ ./a.out
./a.out: error while loading shared libraries: libmylib.so.1:
cannot open shared object file: No such file or directory

因為找不到 libmylib.so.1 所以無法執行程式。
有幾個方式可以處理。

a. 把 libmylib.so.1 安裝到系統的library目錄，如/usr/lib下
b. 設定 /etc/ld.so.conf ，加入一個新的library搜尋目錄，並執行ldconfig
更新快取
c. 設定 LD_LIBRARY_PATH 環境變數來搜尋library
這個例子是加入目前的目錄來搜尋要載作的library
$ LD_LIBRARY_PATH=. ./a.out
Hello world.


3. Dynamically loaded libraries

Dynamicaaly loaded libraries 才是像 windows 所用的 DLL ，在使用到
時才載入，編譯連結時不需要相關的library。動態載入庫常被用於像plug-ins
的應用。

3.1 使用方式
動態載入是透過一套 dl function來處理。
#include 
void *dlopen(const char *filename, int flag);
開啟載入 filename 指定的 library。
void *dlsym(void *handle, const char *symbol);
取得 symbol 指定的symbol name在library被載入的記憶體位址。
int dlclose(void *handle);
關閉dlopen開啟的handle。
char *dlerror(void);
傳回最近所發生的錯誤訊息。

____ dltest.c ____
#include 
#include 
#include 
int main() {
void *handle;
void (*f)();
char *error;

/* 開啟之前所撰寫的 libmylib.so 程式庫 */
handle = dlopen("./libmylib.so", RTLD_LAZY);
if( !handle ) {
fputs( dlerror(), stderr);
exit(1);
}

/* 取得 hello function 的 address */
f = dlsym(handle, "hello");
if(( error=dlerror())!=NULL) {
fputs(error, stderr);
exit(1);
}
/* 呼叫該 function */
f();
dlclose(handle);
}

編譯時要加上 -ldl 參數來與 dl library 連結
$ gcc dltest.c -ldl
結果會印出 Hello 字串
$ ./a.out
Hello

關於dl的詳細內容請參閱 man dlopen

--
參考資料:

Creating a shared and static library with the gnu compiler [gcc]
http://www.adp-gmbh.ch/cpp/gcc/create_lib.html

Program Library HOWTO
http://tldp.org/HOWTO/Program-Library-HOWTO/index.html

APress - Definitive Guide to GCC

------------------------------------------------------------------------------------------------------------------

Makefile

 

GCC=gcc   
  CFLAGS=-Wall   -ggdb   -fPIC   
  #CFLAGS=   
    
  all:   libfunc   
    
  libfunc:func.o   func1.o   
                  $(GCC)   -shared   -Wl,-soname,libfunc.so.1   -o   libfunc.so.1.1   $<   
                  ln   -sf   libfunc.so.1.1   libfunc.so.1   
                  ln   -sf   libfunc.so.1   libfunc.so   
    
  %.o:%.c   
                  $(GCC)   -c   $(CFLAGS)   -o   $@   $<   
    
  clean:   
                  rm   -fr   *.o   
                  rm   -fr   *.so*  

-------------------------------------------------------------------------------

//-----------------------------------------------------------------------------
&&&& GDB
//-----------------------------------------------------------------------------
Install
1. Download gdb-5.2 or gdb-5.3
2. configure gdb
 ./configure --target=arm-linux
3. configure gdbserver
 cd gdb-5.x/gdb/gdbserver
 ./configure --target=arm-linux --host=arm-linux
 Modify <TOPDIR>/gdb/gdbserver/Makefile ==> CC=gcc 改成 CC=arm-linux-gcc
 Modify <TOPDIR>/gdb/gdbserver/config.h ==> //#define HAVE_SYS_REG_H 1
4. <TOPDIR>/make
5. <TOPDIR>/gdb/gdbserver/make
6. Copy <TOPDIR>/gdb/gdb to /usr/local/arm/2.95.3/bin/arm-linux-gdb
7. Copy <TOPDIR>/gdb/gdbserver/gdbserver to Ramdisk

Usage
1. Compiler example with -g
   # arm-linux-gcc -g hello.c -o hello
2. Add hello and gdbserver to ramdisk
3. On host
   # ddd --debugger arm-linux-gdb hello
4. On target (create connect to host )
   # ./gdbserver 192.168.121.196:1234 hello
                 (host IP)
5. On host, input the following command on ddd prompt console
   # target remote 192.168.121.125:1234
                   (target IP)

Run Command:
cont
break hanori.c:551
next 

//-----------------------------------------------------------------------------
&&&& ksymoops
//-----------------------------------------------------------------------------	
ksymoops –v vmlinux –m system.map < oops file	

//-----------------------------------------------------------------------------
&&&& Ramdisk
//-----------------------------------------------------------------------------
dd if=/dev/zero of=ramdisk.img bs=4096k count=1
mkfs.ext2 ramdisk.img
mount -o loop ramdisk.img /mnt/ramdisk
cp XXXX
umount /mnt/ramdisk
gzip ramdisk.img

//-----------------------------------------------------------------------------
&&&& udhcpc
//-----------------------------------------------------------------------------
./etc/udhcpc
./usr/share/udhcpc

//-----------------------------------------------------------------------------
3 mount and umount：
mount –t type dev dir：?准的mount command，用?加?usb drive，cdrom等等??到某??案?下，需要mount以后
linux才可以??到?些??
umount: 就是unmount 啦~~~
4 chown 修改文件的ownership
如果用window登?vm linux的samba出?不能write的情?，是因?登?的?候用的是guest?限，可以在linux下用下面的命令
chown –R nobody.nobody [file_name] 把文件的ownership改?nobody，就是不?于任何人，那?就可以write了
也可以用 chmod 777 file ?修改?案的???限
5 ls：同window下的dir，列出?案和?案?
6 mkdir： ?建目?
7 rm： ?除目?或文件
8 cp：就是copy，常用的option有-a –f …

cmd –-help： 就可以看到cmd 和cmd option的介?了：）

?有就是一些特殊符?，例如”\” 表示root path，”/”表示最外面的一?path，在makefile里面?些符?也是??意思~
例如，
cd \ : 就是?到root path下
cd / : 就是?到最外面的path


//-----------------------------------------------------------------------------
&&&& 20090706  -> Init call
//-----------------------------------------------------------------------------
Linux中的initcall 2007-03-12 10:31 2007-03-12 10:31 linux 2.6中把initcall又分成了若干种?，
主要用???不同的initcall的?用次序，由于initcall中的?用次序是?机的，所以不能保?某些重要的初始化先?行。
linux 2.6中把initcall又分成了若干種類，主要用來區別不同的initcall的調用次序，由於initcall中的調用次
序是隨機的，所以不能保證某些重要的初始化先運行。 
分成了以下几?initcall,按?行?序先后排列：分成了以下幾個initcall,按執行順序先後排列： 
pure_initcall：最先?行的，不依?于任何其他初始化函?。 pure_initcall：最先運行的，不依賴於任何其他初始化函數。 
core_initcall core_initcall 
core_initcall_sync core_initcall_sync 
postcore_initcall postcore_initcall 
postcore_initcall_sync postcore_initcall_sync 
arch_initcall arch_initcall 
arch_initcall_sync arch_initcall_sync 
subsys_initcall subsys_initcall 
subsys_initcall_sync subsys_initcall_sync 
fs_initcall fs_initcall 
fs_initcall_sync fs_initcall_sync 
rootfs_initcall rootfs_initcall 
device_initcall device_initcall 
device_initcall_sync device_initcall_sync 
late_initcall late_initcall 
late_initcall_sync late_initcall_sync 
可以看一下些x86中pci初始化的代?，首先是pci_access_init，??函?是arch_initcall的，然后是pci_legacy_init，??函?是subsys_initcall的，然后是pcibios_irq_init，??函?也是subsys_initcall的，然后是pcibios_assign_resources??函?是fs_initcall的，最后才是pci_init，??函?是device_initcall的，??就把整?pci初始化?程分?了。可以看一下些x86中pci初始化的代碼，首先是pci_access_init，這個函數是arch_initcall的，然後是pci_legacy_init，這個函數是subsys_initcall的，然後是pcibios_irq_init，這個函數也是subsys_initcall的，然後是pcibios_assign_resources這個函數是fs_initcall的，最後才是pci_init，這個函數是device_initcall的，這樣就把整個pci初始化過程分開了。  

//--------------------------------------------------------------
&&&& Shell commands
//--------------------------------------------------------------
man
info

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
	
//--------------------------------------------------------------
	File operation
//--------------------------------------------------------------
chown [-R] [owner] [:group] file

//--------------------------------------------------------------
&&&& Bug On	
//--------------------------------------------------------------
BUG_ON
WARN_ON

作用：一些?核?用可以用?方便??bug，提供?言并?出信息。最常用的??是BUG()和BUG_ON()。?被?用的?候，
它??引?oops，?致?的回溯和??信息的打印。?什么?些?明??致 oops跟硬件的体系?构是相?的。
大部分体系?构把BUG()和BUG_ON()定?成某种非法操作，??自然??生需要的oops。你可以把?些?用?作?言使用，
想要?言某种情?不??生 


arch/arm/include/asm/bug.h:10:#define BUG()            __bug(__FILE__, __LINE__)
arch/arm/include/asm/bug.h:15:#define BUG()            do { *(int *)0 = 0; } while (1)

arch/arm/kernel/traps.c:760:void __attribute__((noreturn)) __bug(const char *file, int line)
arch/arm/kernel/traps.c:768:EXPORT_SYMBOL(__bug);

void __attribute__((noreturn)) __bug(const char *file, int line)
{
	printk(KERN_CRIT"kernel BUG at %s:%d!\n", file, line);
	*(int *)0 = 0;

	/* Avoid "noreturn function does return" */
	for (;;);
}

linux-2.6.35/include/asm-generic/bug.h:100:#define WARN_ON(condition) ({                                           \
linux-2.6.35/include/asm-generic/bug.h:134:#define WARN_ON(condition) ({   

//--------------------------------------------------------------
&&&& Schedule
//--------------------------------------------------------------

POSIX.1b 定義了一系列的系統呼叫，去提供即時(Real-time)需求的支援，實作細節和實際效能則由各作業系統自行
負責。當然，Linux 也依循了這標準，讓各個 Process 有能力的在有限度的範圍內，調整自己的在系統上排程。這裡
所講，並不只是一般常見的系統優先權機制，而是建構在其之上的進階排程實作。

首先，可以從 sched_getscheduler(pid_t pid) 的回傳值中，取得目前程式的排程方法，有助於了解當前的排程情形，
其可能回傳值如下：

SCHED_OTHER
SCHED_FIFO
SCHED_RR
SCHED_BATCH

範例原始碼(sched_policy.c)：
#include <stdio.h>
#include <sched.h>

const char *sched_policy[] = {
"SCHED_OTHER",
"SCHED_FIFO",
"SCHED_RR",
"SCHED_BATCH"
};

int main(int argc, char *argv[])
{
printf("Scheduler Policy is %s.\n", sched_policy[sched_getscheduler(0)]);
return 0;
}

Compiling it:
gcc sched_policy.c -o sched_policy

Results:
Scheduler Policy is SCHED_OTHER

標準預設的排程方法是 SCHED_OTHER，意味 Kernel 並不會為這些一般性 Process 做特別的即時排程處理。因為，
我們所寫的程式，都沒有被特殊設定，所得到的將都會是使用 SCHED_OTHER。

值得探討的是 SCHED_FIFO 和 SCHED_RR，這是為即時(Real-time)需求所設計的兩種排程類型，在運作規則上，
其實兩者是同樣的東西，只是 SCHED_RR 擁有時段分配的制約機制。

SCHED_FIFO(First In-First Out)

SCHED_FIFO 顧名思義就是『先進先出(First In First Out)』，一但 Procees 是 FIFO 模式，在被 Kernel 的
排程器設為可運行時，將會立即先佔並插隊執行，比同樣系統優先權的其他『一般 Process』還優先，除非有系
統優先權比較高的 Process 正在佔用時間，否則 FIFO Process 通常都會優先佔用。

另外，FIFO Process若是使用 sched_yield() 或是遭暫停而讓出CPU時間，將會被重新排在當時同優先權的最後，
等待其他同優先權的 Process 完畢後，再度被運行。所以 SCHED_FIFO ，永遠會有最大的機會被先執行。

SCHED_RR(Round-robin)

而被設定為 SCHED_RR 的 Process，基本上排程行為和 SCHED_FIFO 一樣，不同的是 Process 將被 Kernel 分配一個 
timeslice 去限制時間，時間一但用盡，將會被暫停以讓出 CPU。

SCHED_BATCH

大部份排程方法都是被 POSIX 所定義，唯『SCHED_BATCH』是 Linux 獨有的，被實作於 Linux Kernel 2.6.16 
之後。被設定 SCHED_BATCH 的 Process，將會在系統沒有其他可運行的 Process 時(Idle)，才會被執行，而且
不被優先權所影響而導致 Process 提前執行。

至於如何設定排程方法，可這樣實作：
struct sched_param sp = {
.sched_priority = 1
};

sched_setscheduler(0, SCHED_FIFO, &sp);

一般來說，如何去調度 Process ，都是由 Kernel 全權處理，對於撰寫應用程式的開發者來說，除非是有特殊需求，
不然不用去考慮這些排程的問題。本文目的，是針對有這樣額外需求的程式，開發人員可參考系統所提供的呼叫，
以對排程器做些特殊的調度。

==> sched_setscheduler user/kernel 都可以呼叫
User mode 可以 call this function 來設定 user thread priority 於 1 ~ 99

/*********************************************************************/
/*********************************************************************/
//---------------------------------------------------------------------
&&&& Kernel API
//---------------------------------------------------------------------
le32_to_cpu
cpu_to_le32

** Atomic
#include <asm/atomic.h>
atomic_t v = ATOMIC_INIT(value);
void atomic_set(atomic_t *v, int i);
int atomic_read(atomic_t *v);
void atomic_add(int i, atomic_t *v);
void atomic_sub(int i, atomic_t *v);
void atomic_inc(atomic_t *v);
void atomic_dec(atomic_t *v);
int atomic_inc_and_test(atomic_t *v);
int atomic_dec_and_test(atomic_t *v);
int atomic_sub_and_test(int i, atomic_t *v);
int atomic_add_negative(int i, atomic_t *v);
int atomic_add_return(int i, atomic_t *v);
int atomic_sub_return(int i, atomic_t *v);
int atomic_inc_return(atomic_t *v);
int atomic_dec_return(atomic_t *v);
Atomically access integer variables. The atomic_t variables must be accessed
only through these functions.
#include <asm/bitops.h>
void set_bit(nr, void *addr);
void clear_bit(nr, void *addr);
void change_bit(nr, void *addr);
test_bit(nr, void *addr);
int test_and_set_bit(nr, void *addr);
int test_and_clear_bit(nr, void *addr);
int test_and_change_bit(nr, void *addr);
Atomically access bit values; they can be used for flags or lockvariables. Using
these functions prevents any race condition related to concurrent access to the
bit.

** API: spinlock 
spin_lock
spin_lock_irq
spin_lock_irqsave  -> critial section
spin_unlock
spin_unlock_irq
spin_unlock_irqrestore
spin_lock_init
spin_trylock
spin_is_locked

read_lock
read_lock_irq
read_lock_irqsave
read_unlock
read_unlock_irq
read_unlock_irqrestore
write_lock
write_lock_irq
write_lock_irq_save
write_unlock
write_unlock_irq
write_unlock_irqrestore
write_trylock
rwlock_init

** API: Semaphore
Semaphore
sema_init
init_MUTEX
init_MUTEX_LOCKED
down_interruptible
down
down_trylock
up
down_timeout ***

** Mutex
mutex_lock
mutex_unlock
mutex_trylock
mutex_is_locked

** Completion
struct completion		cmd_completion;
wait_for_completion_interruptible_timeout
complete

** API: Wait queue
struct wait_queue *wq = NULL; /* global variable */ 
while ( is_full ) 
{ 
  interruptible_sleep_on( &wq ); 
} 
write_to_buffer(); 
/////
if ( !is_empty ) 
{ 
  read_from_buffer(); 
  wake_up_interruptible( &wq ); 
} 

typedef struct { /* */ } wait_queue_head_t;
void init_waitqueue_head
DECLARE_WAIT_QUEUE(queue);
wait_event
wait_event_interruptible
wait_event_timeout
wait_event_interruptible_timeout
wake_up
wake_up_interruptible
wake_up_nr
wake_up_interruptible_nr
wake_up_all
wake_up_interruptible_all
wake_up_interruptible_sync

** API: DMA
dma_alloc_coherent
dma_pool_create
dma_pool_alloc
dma_map_single
dma_unmap_single

** API: Allocate memory
alloc_page         -> return page struct pointer, one page
alloc_pages        -> return page struct pointer, multiple pages
__get_free_page    -> return logic address
__get_free_pages
get_zeroed_page

__free_pages
free_pages
free_page

//---------------------------------------------------------------------
&&&& 析list_head結構
//---------------------------------------------------------------------
include/linux/list.h

struct list_head {
	struct list_head *next, *prev;
};

list_head結構用於構造雙向環形鏈表

LIST_HEAD(head) : 定義一個空表頭
	struct list_head head = {&head,&head};

INIT_LIST_HEAD(head) : 初始化一個已定義的表頭;
	head->next = head;
	head->prev = head;

list_add(entry,head);	將entry添加到head之後,用於構造堆棧
	head->next->prev = entry; 
	entry->next = head->next; 
	entry->prev = head;	      
	head->next = entry;

list_add_tail(entry,head) : 將entry添加到head之前,用於構造隊列
	head->prev = entry;
	entry->next = head;		
	entry->prev = head->prev;
	head->prev->next = entry;

list_del(entry) : 刪除entry
	entry->next->prev = entry->prev;
	entry->prev->next = entry->next;	

list_del_init(entry) : 刪除並復位entry
	entry->next->prev = entry->prev;
	entry->prev->next = entry->next;	
	entry->next = entry;
	entry->prev = entry;
	
list_empty(head) : 測試環形鏈表是否為空
	(head->next == head)

list_splice(list,head) : 將兩個環形鏈表合成一個大表
	list->prev->next = head->next;
	list->next->prev = head;
	head->next->prev = list->prev;
	head->next = list->next;

list_entry(ptr,type,member) : 如果type結構中member的地址是ptr,則返回type結構的地址
	((type *)((char *)(ptr)-(unsigned long)(&((type *)0)->member)))

list_for_each(entry,head) : 遍歷鏈表
	for (entry = (head)->next; entry != (head); entry = entry->next)

//---------------------------------------------------------------------
&&&& SoftIrq Tasklet
//---------------------------------------------------------------------

//---------------------------------------------------------------------
&&&& Character Device
//---------------------------------------------------------------------
register_chrdev     -> old, not use now
unregister_chrdev   -> old, not use now
cdev_init
cdev_add
cdev_del

//---------------------------------------------------------------------
&&&& Block Device
//---------------------------------------------------------------------

//---------------------------------------------------------------------
&&&& Kernel Module location
//---------------------------------------------------------------------
./lib/modules/3.18

//---------------------------------------------------------------------
&&&& oldconfig
//---------------------------------------------------------------------
It reads the existing .config file and prompts the user for options in the current 
kernel source that are not found in the file. This is useful when taking an existing
 configuration and moving it to a new kernel.

//---------------------------------------------------------------------
&&&& printk
//---------------------------------------------------------------------
=> include/linux/kern_levels.h
#define KERN_SOH	"\001"		/* ASCII Start Of Header */
#define KERN_SOH_ASCII	'\001'

#define KERN_EMERG	KERN_SOH "0"	/* system is unusable */
#define KERN_ALERT	KERN_SOH "1"	/* action must be taken immediately */
#define KERN_CRIT	KERN_SOH "2"	/* critical conditions */
#define KERN_ERR	KERN_SOH "3"	/* error conditions */
#define KERN_WARNING	KERN_SOH "4"	/* warning conditions */
#define KERN_NOTICE	KERN_SOH "5"	/* normal but significant condition */
#define KERN_INFO	KERN_SOH "6"	/* informational */
#define KERN_DEBUG	KERN_SOH "7"	/* debug-level messages */

#define KERN_DEFAULT	KERN_SOH "d"	/* the default kernel loglevel */

=> pr_fmt
#define pr_fmt(fmt) KBUILD_MODNAME ": " fmt

#include <linux/clk.h>
#include <linux/clockchips.h>
#include <linux/interrupt.h>
...

=> include/linux/printk.h
#define pr_emerg(fmt, ...) \
	printk(KERN_EMERG pr_fmt(fmt), ##__VA_ARGS__)
#define pr_alert(fmt, ...) \
	printk(KERN_ALERT pr_fmt(fmt), ##__VA_ARGS__)
#define pr_crit(fmt, ...) \
	printk(KERN_CRIT pr_fmt(fmt), ##__VA_ARGS__)
#define pr_err(fmt, ...) \
	printk(KERN_ERR pr_fmt(fmt), ##__VA_ARGS__)
#define pr_warning(fmt, ...) \
	printk(KERN_WARNING pr_fmt(fmt), ##__VA_ARGS__)
#define pr_warn pr_warning
#define pr_notice(fmt, ...) \
	printk(KERN_NOTICE pr_fmt(fmt), ##__VA_ARGS__)
#define pr_info(fmt, ...) \
	printk(KERN_INFO pr_fmt(fmt), ##__VA_ARGS__)

=> rating limit
printk_once

=> dynamic debug
The behaviour of pr_debug()/dev_dbg()s are controlled via writing to a
control file in the 'debugfs' filesystem. Thus, you must first mount
the debugfs filesystem, in order to make use of this feature.
Subsequently, we refer to the control file as:
<debugfs>/dynamic_debug/control. For example, if you want to enable
printing from source file 'svcsock.c', line 1603 you simply do:

nullarbor:~ # echo 'file svcsock.c line 1603 +p' >
				<debugfs>/dynamic_debug/control

#if defined(CONFIG_DYNAMIC_DEBUG)
/* dynamic_pr_debug() uses pr_fmt() internally so we don't need it here */
#define pr_debug(fmt, ...) \
	dynamic_pr_debug(fmt, ##__VA_ARGS__)
#elif defined(DEBUG)
#define pr_debug(fmt, ...) \
	printk(KERN_DEBUG pr_fmt(fmt), ##__VA_ARGS__)
#else
#define pr_debug(fmt, ...) \
	no_printk(KERN_DEBUG pr_fmt(fmt), ##__VA_ARGS__)
#endif

//---------------------------------------------------------------------
&&&& systemd
//---------------------------------------------------------------------
/etc/systemd/system/

# systemctl start [name.service]
# systemctl stop [name.service]
# systemctl restart [name.service]
# systemctl reload [name.service]
$ systemctl status [name.service]
# systemctl is-active [name.service]
$ systemctl list-units --type service --all

//---------------------------------------------------------------------
&&&& kernel symbol
//---------------------------------------------------------------------
There are 2 files that are used as a kernel symbol table:
1./proc/kallsyms
2.System.map

//---------------------------------------------------------------------
&&&& pr_fmt
//---------------------------------------------------------------------
It's a bit unclear what subsystem/driver emits some messages to dmesg in function mtk_init_timer().
Use pr_fmt to auto-prefix the messages appropriately.

+#define pr_fmt(fmt)	KBUILD_MODNAME ": " fmt
+

==>
builtin_platform_driver

==>
sysfs bound/unbound

//---------------------------------------------------------------------
//---------------------------------------------------------------------
./include/asm-generic
builtin_platform_driver_probe() 

//---------------------------------------------------------------------
&&&& CGroup
//---------------------------------------------------------------------
Control cgroups, usually referred to as cgroups, are a Linux kernel
       feature which allow processes to be organized into hierarchical
       groups whose usage of various types of resources can then be limited
       and monitored.  The kernel's cgroup interface is provided through a
       pseudo-filesystem called cgroupfs.  Grouping is implemented in the
       core cgroup kernel code, while resource tracking and limits are
       implemented in a set of per-resource-type subsystems (memory, CPU,
       and so on).

//---------------------------------------------------------------------
&&&& seccomp
//---------------------------------------------------------------------
"secure computing" (seccomp)

a numeric "Seccomp" field was added to /proc/PID/status. 
Reading that file will allow a process to discover its seccomp mode 
(0 for disabled, 1 for strict, and 2 for filter)


