10,000개도 버거움
```
# cp /mnt/host/share/manjae/ . -rf


[  198.248158] cp invoked oom-killer: gfp_mask=0x100cc0(GFP_USER), order=0, oom_score_adj=0
[  198.251451] CPU: 0 PID: 138 Comm: cp Not tainted 6.6.0-ga24278ea74b2 #1
[  198.251775] Hardware name: linux,dummy-virt (DT)
[  198.251965] Call trace:
[  198.252222]  dump_backtrace+0x90/0xe8
[  198.253151]  show_stack+0x18/0x24
[  198.253258]  dump_stack_lvl+0x48/0x60
[  198.253538]  dump_stack+0x18/0x24
[  198.253684]  dump_header+0x44/0x220
[  198.254163]  oom_kill_process+0x134/0x2dc
[  198.254489]  out_of_memory+0xdc/0x598
[  198.254741]  __alloc_pages+0xbd0/0xd14
[  198.254996]  __alloc_pages_bulk+0x394/0x6f8
[  198.255152]  copy_splice_read+0xac/0x284
[  198.255332]  v9fs_file_splice_read+0x2c/0x38
[  198.255547]  vfs_splice_read+0xac/0x10c
[  198.255929]  splice_direct_to_actor+0xa4/0x250
[  198.256254]  do_splice_direct+0x90/0xdc
[  198.256466]  do_sendfile+0x2f8/0x3ac
[  198.256655]  __arm64_sys_sendfile64+0x130/0x13c
[  198.257056]  invoke_syscall+0x48/0x114
[  198.257223]  el0_svc_common.constprop.0+0x40/0xe8
[  198.257742]  do_el0_svc+0x20/0x2c
[  198.257909]  el0_svc+0x40/0xf4
[  198.258092]  el0t_64_sync_handler+0x13c/0x158
[  198.258435]  el0t_64_sync+0x190/0x194
[  198.259279] Mem-Info:
[  198.259678] active_anon:17 inactive_anon:332 isolated_anon:0
[  198.259678]  active_file:0 inactive_file:0 isolated_file:0
[  198.259678]  unevictable:215059 dirty:0 writeback:0
[  198.259678]  slab_reclaimable:5630 slab_unreclaimable:1580
[  198.259678]  mapped:546 shmem:15 pagetables:65
[  198.259678]  sec_pagetables:0 bounce:0
[  198.259678]  kernel_misc_reclaimable:0
[  198.259678]  free:14212 free_pcp:1101 free_cma:8085
[  198.265859] Node 0 active_anon:68kB inactive_anon:1328kB active_file:0kB inactive_file:0kB unevictable:860236kB isolated(anon):0kB isolated(file):0kB mapped:2184kB dirty:0kB writeback:0kB shmem:60kB shmem_thp:0kB shmem_pmdmapped:0kB anon_thp:0kB writeback_tmp:0kB kernel_stack:976kB pagetables:260kB sec_pagetables:0kB all_unreclaimable? yes
[  198.267522] Node 0 DMA free:56848kB boost:0kB min:22528kB low:28160kB high:33792kB reserved_highatomic:2048KB active_anon:68kB inactive_anon:1328kB active_file:0kB inactive_file:0kB unevictable:860236kB writepending:0kB present:1082368kB managed:957884kB mlocked:0kB bounce:0kB free_pcp:4404kB local_pcp:3920kB free_cma:32340kB
[  198.273410] lowmem_reserve[]: 0 0 0 0
[  198.273659] Node 0 DMA: 18*4kB (MC) 5*8kB (M) 8*16kB (UMHC) 5*32kB (MH) 10*64kB (UMHC) 4*128kB (M) 4*256kB (M) 8*512kB (UMHC) 7*1024kB (UMHC) 5*2048kB (UMC) 8*4096kB (MC) = 56848kB
[  198.276209] Node 0 hugepages_total=0 hugepages_free=0 hugepages_surp=0 hugepages_size=1048576kB
[  198.276950] Node 0 hugepages_total=0 hugepages_free=0 hugepages_surp=0 hugepages_size=32768kB
[  198.277092] Node 0 hugepages_total=0 hugepages_free=0 hugepages_surp=0 hugepages_size=2048kB
[  198.277236] Node 0 hugepages_total=0 hugepages_free=0 hugepages_surp=0 hugepages_size=64kB
[  198.277666] 215076 total pagecache pages
[  198.278512] 0 pages in swap cache
[  198.278955] Free swap  = 0kB
[  198.279409] Total swap = 0kB
[  198.280284] 270592 pages RAM
[  198.280405] 0 pages HighMem/MovableOnly
[  198.280998] 31121 pages reserved
[  198.281068] 8192 pages cma reserved
[  198.281132] 0 pages hwpoisoned
[  198.281257] Tasks state (memory values in pages):
[  198.281330] [  pid  ]   uid  tgid total_vm      rss pgtables_bytes swapents oom_score_adj name
[  198.281620] [     76]     0    76      739      416    45056        0             0 syslogd
[  198.282173] [     80]     0    80      739      384    49152        0             0 klogd
[  198.282725] [     98]   100    98      610       98    40960        0             0 tee-supplicant
[  198.283963] [    126]     0   126      739       96    49152        0             0 udhcpc
[  198.285700] [    127]     0   127      739      448    45056        0             0 sh
[  198.286342] [    138]     0   138      871      512    45056        0             0 cp
[  198.287613] oom-kill:constraint=CONSTRAINT_NONE,nodemask=(null),cpuset=/,mems_allowed=0,global_oom,task_memcg=/,task=cp,pid=138,uid=0
[  198.290389] Out of memory: Killed process 138 (cp) total-vm:3484kB, anon-rss:512kB, file-rss:1536kB, shmem-rss:0kB, UID:0 pgtables:44kB oom_score_adj:0
Killed
```