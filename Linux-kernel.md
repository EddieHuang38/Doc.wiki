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
