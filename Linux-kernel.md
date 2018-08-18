### Kernel API

<pre>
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

</pre>

### 析list_head結構
<pre>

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

</pre>

### SoftIrq Tasklet


### Character Device

<pre>
register_chrdev     -> old, not use now
unregister_chrdev   -> old, not use now
cdev_init
cdev_add
cdev_del
</pre>

### Block Device


### Kernel Module location
<pre>
./lib/modules/3.18
</pre>

### printk

<pre>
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

</pre>

### Init call
<pre>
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
</pre>

### Bug On	
<pre>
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
</pre>

### Schedule

POSIX.1b 定義了一系列的系統呼叫，去提供即時(Real-time)需求的支援，實作細節和實際效能則由各作業系統自行負責。當然，Linux 也依循了這標準，讓各個 Process 有能力的在有限度的範圍內，調整自己的在系統上排程。這裡所講，並不只是一般常見的系統優先權機制，而是建構在其之上的進階排程實作。

首先，可以從 sched_getscheduler(pid_t pid) 的回傳值中，取得目前程式的排程方法，有助於了解當前的排程情形，其可能回傳值如下：

<pre>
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

</pre>

標準預設的排程方法是 SCHED_OTHER，意味 Kernel 並不會為這些一般性 Process 做特別的即時排程處理。因為，我們所寫的程式，都沒有被特殊設定，所得到的將都會是使用 SCHED_OTHER。

值得探討的是 SCHED_FIFO 和 SCHED_RR，這是為即時(Real-time)需求所設計的兩種排程類型，在運作規則上，其實兩者是同樣的東西，只是 SCHED_RR 擁有時段分配的制約機制。

SCHED_FIFO(First In-First Out)

SCHED_FIFO 顧名思義就是『先進先出(First In First Out)』，一但 Procees 是 FIFO 模式，在被 Kernel 的排程器設為可運行時，將會立即先佔並插隊執行，比同樣系統優先權的其他『一般 Process』還優先，除非有系統優先權比較高的 Process 正在佔用時間，否則 FIFO Process 通常都會優先佔用。

另外，FIFO Process若是使用 sched_yield() 或是遭暫停而讓出CPU時間，將會被重新排在當時同優先權的最後，等待其他同優先權的 Process 完畢後，再度被運行。所以 SCHED_FIFO ，永遠會有最大的機會被先執行。

SCHED_RR(Round-robin)

而被設定為 SCHED_RR 的 Process，基本上排程行為和 SCHED_FIFO 一樣，不同的是 Process 將被 Kernel 分配一個 timeslice 去限制時間，時間一但用盡，將會被暫停以讓出 CPU。

SCHED_BATCH

大部份排程方法都是被 POSIX 所定義，唯『SCHED_BATCH』是 Linux 獨有的，被實作於 Linux Kernel 2.6.16 之後。被設定 SCHED_BATCH 的 Process，將會在系統沒有其他可運行的 Process 時(Idle)，才會被執行，而且不被優先權所影響而導致 Process 提前執行。

至於如何設定排程方法，可這樣實作：
<pre>
struct sched_param sp = {
.sched_priority = 1
};

sched_setscheduler(0, SCHED_FIFO, &sp);
</pre>

一般來說，如何去調度 Process ，都是由 Kernel 全權處理，對於撰寫應用程式的開發者來說，除非是有特殊需求，不然不用去考慮這些排程的問題。本文目的，是針對有這樣額外需求的程式，開發人員可參考系統所提供的呼叫，以對排程器做些特殊的調度。

==> sched_setscheduler user/kernel 都可以呼叫  
User mode 可以 call this function 來設定 user thread priority 於 1 ~ 99


