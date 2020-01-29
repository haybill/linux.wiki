## DAX documentation in the kernel

* [Direct Access for files (top of tree)](
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/filesystems/dax.txt)
* [Direct Access for files (v4.4)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/filesystems/dax.txt?id=afd2ff9b7e1b367172f18ba7f693dfb62bdcb2dc)
* [Direct Access for files (v4.9)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/filesystems/dax.txt?id=69973b830859bc6529a7a0468ba0d80ee5117826)
* [Direct Access for files (v4.14)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/filesystems/dax.txt?id=bebc6082da0a9f5d47a1ea2edc099bf671058bd40)
* [Direct Access for files (v5.4)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/filesystems/dax.txt?id=219d54332a09e8d8741c1e1982f5eae56099de85)

## the state of DAX as an experimental feature, etc

[The 2019 Linux Storage, Filesystem, and Memory-Management Summit](https://lwn.net/Articles/lsfmm2019/)
* [DAX semantics By Ted Ts'o & Jake Edge May 13, 2019 LSFMM 2019](https://lwn.net/Articles/787973/)
* [The end of the DAX experiment By Dan Williams & Jonathan Corbet May 2, 2019 LSFMM 2019](https://lwn.net/Articles/787233/)

[The 2018 Linux Storage, Filesystem, and Memory-Management Summit](https://lwn.net/Articles/lsfmm2018/)
* [Willy's memory-management to-do list By Jonathan Corbet April 30, 2018 LSFMM 2018](https://lwn.net/Articles/753078/)

[The 2017 Linux Storage, Filesystem, and Memory-Management Summit](https://lwn.net/Articles/lsfmm2017/)
* [The future of DAX By Ross Zwisler & Jonathan Corbet March 27, 2017 LSFMM 2017](https://lwn.net/Articles/717953/)

[The 2016 Linux Storage, Filesystem, and Memory-Management Summit](https://lwn.net/Articles/lsfmm2016/)
* [DAX, mmap(), and a "go faster" flag By Dan Williams & Jake Edge April 26, 2016 LSFMM 2016](https://lwn.net/Articles/684828/)

[The 2015 Linux Storage, Filesystem, and Memory Management Summit](https://lwn.net/Articles/lsfmm2015/)
* [Progress on persistent memory By Matthew Wilcox & Jake Edge March 11, 2015 LSFMM 2015](https://lwn.net/Articles/636096/)
* [Huge pages and persistent memory By Matthew Wilcox & Jonathan Corbet March 17, 2015 LSFMM 2015](https://lwn.net/Articles/636973/)

## Initial set of DAX patches for the ext2 and ext4 file systems (2015-02-16)

The following text and patches are from the original DAX patches for the ext2 and ext4 file systems. [See full patch series description](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=283307c7607de2a06d3bfae4cfbf5a566d457090)

DAX is a replacement for the variation of XIP currently supported by the
ext2 filesystem.  We have three different things in the tree called 'XIP',
and the new focus is on access to data rather than executables, so a name
change was in order.  DAX stands for Direct Access.  The X is for
eXciting.

The new focus on data access has resulted in more careful attention to
races that exist in the current XIP code, but are not hit by the use-case
that it was designed for.  XIP's architecture worked fine for ext2, but
DAX is architected to work with modern filsystems such as ext4 and XFS.
DAX is not intended for use with btrfs; the value that btrfs adds relies
on manipulating data and writing data to different locations, while DAX's
value is for write-in-place and keeping the kernel from touching the data.

DAX was developed in order to support NV-DIMMs, but it's become clear that
its usefuless extends beyond NV-DIMMs and there are several potential
customers including the tracing machinery.  Other people want to place the
kernel log in an area of memory, as long as they have a BIOS that does not
clear DRAM on reboot.

1. Patch 1 is a bug fix, probably worth including in 3.18.
[Patch 1 "mm: fix XIP fault vs truncate race" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=283307c7607de2a06d3bfae4cfbf5a566d457090)

2. Patches 2 & 3 are infrastructure for DAX. [Patch 2 "mm: allow page fault handlers to perform the COW" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2e4cdab0584fa884e0a81c4f45b93ce875c9fcaa)
3. [Patch 3 "vfs,ext2: introduce IS_DAX(inode)" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fbbbad4bc2101e452b24e6e65d3d5e11314a0b5f)

4. Patches 4-8 replace the XIP code with its DAX equivalents, transforming ext2 to use the DAX code as we go.  Note that patch 10 is the Documentation patch. [Patch 4 "dax,ext2: replace XIP read and write with DAX I/O" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d475c6346a38aef3058eba96867bfa726a3cc940)
5. [Patch 5 "dax,ext2: replace ext2_clear_xip_target with dax_clear_blocks" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=289c6aedac981533331428bc933fff21ae332c9e)
6. [Patch 6 "dax,ext2: replace the XIP page fault handler with the DAX page fault handler" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f7ca90b160307d63aaedab8bd451c24a182db20f) 
7. [Patch 7 "dax,ext2: replace xip_truncate_page with dax_truncate_page" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4c0ccfef2e9f7418a6eb0bf07a2fc8f216365b18)
8. [Patch 8 "dax: replace XIP documentation with DAX documentation" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=95ec8daba310b44302d2977dd54b16886527b681)

9. Patches 9-15 clean up after the XIP code, removing the infrastructure 
that is no longer needed and renaming various XIP things to DAX.
Most of these patches were added after Jan found things he didn't
like in an earlier version of the ext4 patch ... that had been copied
from ext2.  So ext2 i being transformed to do things the same way that
ext4 will later.  The ability to mount ext2 filesystems with the 'xip'
option is retained, although the 'dax' option is now preferred.
[Patch 9 "vfs: remove get_xip_mem" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e748dcd095ddee50e7a7deda2e26247715318a2e)
10. [Patch 10 "ext2: remove ext2_xip_verify_sb()" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=0de4830fd49f60d04ba37e8b32f95100f3953c39)
11. [Patch 11 "ext2: remove ext2_use_xip" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ed87e9202035c8564472f5d84e7d5e10f1014029)
12. [Patch 12 "ext2: remove ext2_use_xip" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=07642381d5ad800d021bb80842bfebb100b12fc2)
13. [Patch 13 "vfs,ext2: remove CONFIG_EXT2_FS_XIP and rename CONFIG_FS_XIP to CONFIG_FS_DAX" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6cd176a51e52e5218b1aa97e1ec916bac25a9b7e)
14. [Patch 14 "ext2: remove ext2_aops_xip" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=97443aa809a142b1e6db2ccfb046c3a962907204)
15. [Patch 15 "ext2: get rid of most mentions of XIP in ext2" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=9c3ce9ec58716733232b97771b10f31901caf62e)
16. Patch 16 adds some DAX infrastructure to support ext4.  [Patch 16 "dax: add dax_zero_page_range" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=25726bc15731d42112b579cf73f30edbc43d3973)

17. **Patch 17 adds DAX support to ext4.  It is broadly similar to ext2's DAX
support, but it is more efficient than ext4's due to its support for
unwritten extents.  [Patch 17 "ext4: add DAX functionality" by Ross Zwisler](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=923ae0ff9250430133b3310fe62c47538cf1cbc1) OR [github](https://github.com/torvalds/linux/commit/923ae0ff9250430133b3310fe62c47538cf1cbc1)**

18. Patch 18 is another cleanup patch renaming XIP to DAX. [Patch 18 "brd: rename XIP to DAX" by Matthew Wilcox](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a7a97fc9ff6c2fcec00feb34d9b87b94452b0b78)

## Size of the initial change (2015) to add DAX to ext4

**8 files changed, 179 insertions(+), 37 deletions(-)**

```
billh@billh-Z640 ~/git-repos/linux $ git show 923ae0ff9250430133b | diffstat
 Documentation/filesystems/dax.txt  |    1 
 Documentation/filesystems/ext4.txt |    4 +
 fs/ext4/ext4.h                     |    6 ++
 fs/ext4/file.c                     |   49 +++++++++++++++++++-
 fs/ext4/indirect.c                 |   18 +++++--
 fs/ext4/inode.c                    |   89 +++++++++++++++++++++++++------------
 fs/ext4/namei.c                    |   10 +++-
 fs/ext4/super.c                    |   39 +++++++++++++++-
 8 files changed, 179 insertions(+), 37 deletions(-)
billh@billh-Z640 ~/git-repos/linux $ 
```

## Initial set of XFS DAX changes (2015-06-04)

1. Patches submitted with FXS DAX changes:
   1. [Patch 1 "xfs: mmap lock needs to be inside freeze protection" by Dave Chinner](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ec56b1f1fdc69599963574ce94cc5693d535dd64)
   2. [Patch 2 "dax: don't abuse get_block mapping for endio callbacks" by Dave Chinner](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e842f2903908934187af7232fb5b21da527d1757)
   3. [Patch 3 "dax: expose __dax_fault for filesystems with locking constraints" by Dave Chinner](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ce5c5d554dc47a4fb4360c84b72231fea081e7a0)
2. [Patch 2 "xfs: add DAX file operations support" by Dave Chinner](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6b698edeeef00c127d73501b386590299f01327a)
3. [Patch 3 "xfs: add DAX block zeroing support" by Dave Chinner](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4f69f578a87d39c20b1ff70005a125e4594c3de8)
4. [Patch 4 "xfs: add DAX truncate support" by Dave Chinner](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=9969441f9f86a8a7de8c36514fa789e5f5d83145)
5. [Patch 5 "xfs: add DAX IO path support" by Dave Chinner](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6e1ba0bcb84b3f97616feb07c27f974509ba57be)
6. [Patch 6 "xfs: add initial DAX support" by Dave Chinner](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cbe4dab119f211ff6642d617f541087894e99e4f)

## Initial set of BTRFS DAX changes (TBD)

BTRFS is working on making DAX changes.  4 version of the DAX support have set have been circulated:[\[v4,00/18\] btrfs dax support](https://patchwork.kernel.org/cover/10922191/)

The BTRFS DAX development is being done on the btrfs-dax barch on this repo: https://github.com/goldwynr/linux/commits/btrfs-dax

```billh@ATCD45KDGM:~$ git clone https://github.com/goldwynr/linux.git btrfs-linux
Cloning into 'btrfs-linux'...
remote: Enumerating objects: 7778057, done.
remote: Total 7778057 (delta 0), reused 0 (delta 0), pack-reused 7778057
Receiving objects: 100% (7778057/7778057), 2.77 GiB | 9.80 MiB/s, done.
Resolving deltas: 100% (6445408/6445408), done.
Checking out files: 100% (62911/62911), done.
billh@ATCD45KDGM:~$
billh@ATCD45KDGM:~$ cd btrfs-linux/
billh@ATCD45KDGM:~/btrfs-linux$
billh@ATCD45KDGM:~/btrfs-linux$ git checkout btrfs-dax
Checking out files: 100% (45330/45330), done.
Branch 'btrfs-dax' set up to track remote branch 'btrfs-dax' from 'origin'.
Switched to a new branch 'btrfs-dax'
billh@ATCD45KDGM:~/btrfs-linux$
billh@ATCD45KDGM:~/btrfs-linux$ grep -r -f ../linux/iomap fs/btrfs/
fs/btrfs/iomap.c:               ret = iomap_zero_range(inode, offset, len, NULL, &btrfs_iomap_ops);
billh@ATCD45KDGM:~/btrfs-linux$
billh@ATCD45KDGM:~/btrfs-linux$ git checkout master

Checking out files: 100% (45330/45330), done.
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
billh@ATCD45KDGM:~/btrfs-linux$
billh@ATCD45KDGM:~/btrfs-linux$ grep -r -f ../linux/iomap fs/btrfs/
billh@ATCD45KDGM:~/btrfs-linux$
```

BTRFS DAX is not taking advantage of the fs/iomap/ code at this point.  See above where BTRFS only uses iomap_zero_range() from the fs/iomap/ code.

## Dave Chinner recommendation: as FS-DAX requires the filesystem to use the fs/iomap/ extent mapping implementation

While we were evaluating OCFS2 and GFS2, we did get the following [comments from Dave Chinner](https://www.mail-archive.com/cluster-devel@redhat.com/msg14039.html) about the relative ease of adding DAX support to GFS2 and/or OCFS2:

```
You're probably best from a DAX implementation POV to head down the GFS2 path,
as FS-DAX requires the filesystem to use the fs/iomap/ extent mapping implementation.

GFS2 is already partially ported to use the iomap infrastructure, though more work
is needed to provide the iomap functionality DAX requires.

OCFS2 would require a lot more work on this front....
```

## Creating fs/iomap.c -> fs/iomap/* (after DAX was in the kernel)

On [June 21, 2016](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ae259a9c8593f98aa60d045df978a5482a67c53f), fs/iomap.c was added to the Linux kernel.

Initially the set of external procedures that this provided was small:
```
billh@ATCD45KDGM:~/linux$ git show ae259a9c8593f98aa60d045df978a5482a67c53f | grep EXPORT_SYMBOL_GPL | sed -e "s/^.*EXPORT_SYMBOL_GPL(//" -e "s/);//" | sort
iomap_file_buffered_write
iomap_page_mkwrite
iomap_truncate_page
iomap_zero_range
billh@ATCD45KDGM:~/linux$
````
Note that the [DAX documentation](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/filesystems/dax.txt) calls for using iomap_zero_range.
```
- calling iomap_zero_range() passing appropriate iomap operations instead of
  block_truncate_page() for DAX files
```

In [July 15, 2019](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1c230208f53de479352cdb7fa2f851005df7cdc9), fs/iomap.c was split into multiple files underneath fs/iomap/.  

As of v5.5rc1 kernel, [LWN](https://lwn.net/Articles/806576/) described it this way:

* The XFS **"iomap" code has been moved into into the virtual filesystem layer**, making this infrastructure available to other filesystems. The ext4 filesystem has been modified to use this code. The end result is simpler, more consistent, and hopefully less buggy direct I/O in a number of filesystems.

Dave Chinner did not like this characterization from Jonathan Corbet.  His comments were as follows:

* Large parts of the iomap IO infrastructure has been in the VFS (as fs/iomap.c) for a long time. e.g. FSDAX uses the generic VFS iomap infrastructure and ext4 already uses that.
* What went into the 5.5 kernel was the final piece that allows implementing entire filesystems on iomap without needing to write special filesystem code: a generic, fully functional buffered writeback path.
* IOWs, the ext4 port to the iomap direct IO infrastructure is not related at all to the lifting of the iomap buffered writeback path out of XFS - they just happened to land in the same merge window....

The functions in iomap have now grown to include the following functions (without much real documentation):

```
billh@ATCD45KDGM:~/linux$ grep -r EXPORT_SYMBOL_GPL fs/iomap/ | grep EXPORT_SYMBOL_GPL | sed -e "s/^.*EXPORT_SYMBOL_GPL(//" -e "s/);//" | sort
iomap_bmap
iomap_dio_iopoll
iomap_dio_rw
iomap_fiemap
iomap_file_buffered_write
iomap_file_unshare
iomap_finish_ioends
iomap_invalidatepage
iomap_ioend_try_merge
iomap_is_partially_uptodate
iomap_migrate_page
iomap_page_mkwrite
iomap_readpage
iomap_readpages
iomap_releasepage
iomap_seek_data
iomap_seek_hole
iomap_set_page_dirty
iomap_sort_ioends
iomap_swapfile_activate
iomap_truncate_page
iomap_writepage
iomap_writepages
iomap_zero_range
billh@ATCD45KDGM:~/linux$
```

## v1 DAX -> v2 DAX

Based on this file system evolution thru v5.5rc1, it feels like there are 2 versions of DAX.

Features | v1 DAX (2015) | v2 DAX (2020, v5.5)
---------|---------------|--------------
Basic DAX |  Yes         | Yes
O_DIRECT support | No?   | Yes
blocksize < PAGESIZE supported | No | Yes
iomap functions | 4 | 24
iomap role | small helper library used by a few file system | "iomap" code has been moved into the virtual filesystem layer
kernel engineers | Matthew Wilcox (DAX, ext2), Ross Zwisler (ext4), Dave Chinner (xfs) | Christoph Hellwig (xfs), Darrick J. Wong (iomap), Dave Chinner (xfs), Jan Kara (iomap, ext4), Matthew Bobrowski (ext4)

## v5.5 file system pull requests

[GIT PULL] iomap: new code for 5.5
https://www.spinics.net/lists/linux-ext4/msg68696.html

```
Please pull this series containing all the new iomap code for 5.5.  In
this release, we hoisted as much of XFS' writeback code into iomap as
was practicable, refactored the unshare file data function, added the
ability to perform buffered io copy on write, and tweaked various parts
of the directio implementation as needed to port ext4's directio code
(that will be a separate pull).
```

[GIT PULL] xfs: new code for 5.5
https://lkml.org/lkml/2019/12/1/100

```
Please pull this set of new code for 5.5.  For this release, we changed
quite a few things.  Highlights:

- Fixed some long tail latency problems in the block allocator;
- Removed some long deprecated (and for the past several years no-op)
  mount options and ioctls;
- Strengthened the extended attribute and directory verifiers;
- Audited and fixed all the places where we could return EFSCORRUPTED
  without logging anything;
- Refactored the old SGI space allocation ioctls to make the equivalent
  fallocate calls;
- Fixed a race between fallocate and directio;
- Fixed an integer overflow when files have more than a few billion(!)
  extents;
- Fixed a longstanding bug where quota accounting could be incorrect
  when performing unwritten extent conversion on a freshly mounted fs;
- Fixed various complaints in scrub about soft lockups and
  unresponsiveness to signals;
- De-vtable'd the directory handling code, which should make it faster;
- Converted to the new mount api, for better or for worse;
- Cleaned up some memory leaks;

and quite a lot of other smaller fixes and cleanups.
```

[GIT PULL] ext4 updates for 5.5
http://lkml.iu.edu/hypermail/linux/kernel/1911.3/01310.html

```
This merge window saw the the following new featuers added to ext4:

* Direct I/O via iomap (required the iomap-for-next branch from Darrick
as a prereq).
* Support for using dioread-nolock where the block size < page size.
* Support for encryption for file systems where the block size < page size.
* Rework of journal credits handling so a revoke-heavy workload will
not cause the journal to run out of space.
* Replace bit-spinlocks with spinlocks in jbd2
```

## which file systems are using iomap

Many existing file systems (ext2, ext4, xfs and gfs2) are using the iomap code aready.  OCFS2 and most other Linux file systems do not use iomap:

```
billh@ATCD45KDGM:~/linux$ grep EXPORT_SYMBOL_GPL fs/iomap/* | sed -e "s/^.*EXPORT_SYMBOL_GPL(//" -e "s/);//" > iomap
billh@ATCD45KDGM:~/linux$ grep -rw -f iomap fs/ext2
fs/ext2/inode.c:                error = iomap_zero_range(inode, newsize,
billh@ATCD45KDGM:~/linux$ grep -rw -f iomap fs/ext4
fs/ext4/file.c: ret = iomap_dio_rw(iocb, to, &ext4_iomap_ops, NULL,
fs/ext4/file.c: ret = iomap_dio_rw(iocb, from, &ext4_iomap_ops, &ext4_dio_write_ops,
fs/ext4/file.c:         offset = iomap_seek_hole(inode, offset,
fs/ext4/file.c:         offset = iomap_seek_data(inode, offset,
fs/ext4/inode.c:                return iomap_zero_range(inode, from, length, NULL,
billh@ATCD45KDGM:~/linux$ grep -rw -f iomap fs/xfs
fs/xfs/xfs_aops.c:      iomap_finish_ioends(ioend, error);
fs/xfs/xfs_aops.c:      iomap_sort_ioends(&tmp);
fs/xfs/xfs_aops.c:              iomap_ioend_try_merge(ioend, &tmp, xfs_ioend_merge_private);
fs/xfs/xfs_aops.c:      iomap_invalidatepage(page, 0, PAGE_SIZE);
fs/xfs/xfs_aops.c:      return iomap_writepage(page, wbc, &wpc.ctx, &xfs_writeback_ops);
fs/xfs/xfs_aops.c:      return iomap_writepages(mapping, wbc, &wpc.ctx, &xfs_writeback_ops);
fs/xfs/xfs_aops.c:      return iomap_bmap(mapping, block, &xfs_read_iomap_ops);
fs/xfs/xfs_aops.c:      return iomap_readpage(page, &xfs_read_iomap_ops);
fs/xfs/xfs_aops.c:      return iomap_readpages(mapping, pages, nr_pages, &xfs_read_iomap_ops);
fs/xfs/xfs_aops.c:      return iomap_swapfile_activate(sis, swap_file, span,
fs/xfs/xfs_aops.c:      .set_page_dirty         = iomap_set_page_dirty,
fs/xfs/xfs_aops.c:      .releasepage            = iomap_releasepage,
fs/xfs/xfs_aops.c:      .invalidatepage         = iomap_invalidatepage,
fs/xfs/xfs_aops.c:      .migratepage            = iomap_migrate_page,
fs/xfs/xfs_aops.c:      .is_partially_uptodate  = iomap_is_partially_uptodate,
fs/xfs/xfs_bmap_util.c:  * partial block at the beginning and/or end.  iomap_zero_range is smart
fs/xfs/xfs_bmap_util.c: error = iomap_zero_range(VFS_I(ip), offset, len, NULL,
fs/xfs/xfs_bmap_util.c:  * page could be mmap'd and iomap_zero_range doesn't do that for us.
fs/xfs/xfs_file.c:      ret = iomap_dio_rw(iocb, to, &xfs_read_iomap_ops, NULL,
fs/xfs/xfs_file.c:              error = iomap_zero_range(inode, isize, iocb->ki_pos - isize,
fs/xfs/xfs_file.c:      ret = iomap_dio_rw(iocb, from, &xfs_direct_write_iomap_ops,
fs/xfs/xfs_file.c:      ret = iomap_file_buffered_write(iocb, from,
fs/xfs/xfs_file.c:              offset = iomap_seek_hole(inode, offset, &xfs_seek_iomap_ops);
fs/xfs/xfs_file.c:              offset = iomap_seek_data(inode, offset, &xfs_seek_iomap_ops);
fs/xfs/xfs_file.c:                      ret = iomap_page_mkwrite(vmf,
fs/xfs/xfs_file.c:      .iopoll         = iomap_dio_iopoll,
fs/xfs/xfs_iops.c:              error = iomap_zero_range(inode, oldsize, newsize - oldsize,
fs/xfs/xfs_iops.c:              error = iomap_truncate_page(inode, newsize, &did_zeroing,
fs/xfs/xfs_iops.c:              error = iomap_fiemap(inode, fieinfo, start, length,
fs/xfs/xfs_iops.c:              error = iomap_fiemap(inode, fieinfo, start, length,
fs/xfs/xfs_reflink.c:   return iomap_zero_range(VFS_I(ip), isize, pos - isize, NULL,
fs/xfs/xfs_reflink.c:   error = iomap_file_unshare(inode, offset, len,
billh@ATCD45KDGM:~/linux$ grep -rw -f iomap fs/gfs2
fs/gfs2/aops.c:         error = iomap_readpage(page, &gfs2_iomap_ops);
fs/gfs2/aops.c:         dblock = iomap_bmap(mapping, lblock, &gfs2_iomap_ops);
fs/gfs2/bmap.c: return iomap_zero_range(inode, from, length, NULL, &gfs2_iomap_ops);
fs/gfs2/file.c: ret = iomap_dio_rw(iocb, to, &gfs2_iomap_ops, NULL,
fs/gfs2/file.c: ret = iomap_dio_rw(iocb, from, &gfs2_iomap_ops, NULL,
fs/gfs2/file.c:         ret = iomap_file_buffered_write(iocb, from, &gfs2_iomap_ops);
fs/gfs2/file.c:         ret = iomap_file_buffered_write(iocb, from, &gfs2_iomap_ops);
fs/gfs2/file.c: .iopoll         = iomap_dio_iopoll,
fs/gfs2/file.c: .iopoll         = iomap_dio_iopoll,
fs/gfs2/inode.c:        ret = iomap_fiemap(inode, fieinfo, start, len, &gfs2_iomap_ops);
fs/gfs2/inode.c:                ret = iomap_seek_data(inode, offset, &gfs2_iomap_ops);
fs/gfs2/inode.c:                ret = iomap_seek_hole(inode, offset, &gfs2_iomap_ops);
billh@ATCD45KDGM:~/linux$ grep -rw -f iomap fs/ocfs2
billh@ATCD45KDGM:~/linux$
```

## existing DAX file systems

Based on the file systems that take the best advantage of fs/iomap/, the following packages see like file systems to use as the basis for OCFS2-DAX work:
1. xfs (has DAX and lots of use of fs/iomap/)
2. ext4 (has DAX and lots of use of fs/iomap/)
3. gfs2 (lots of use of fs/iomap/, but without DAX)

The following file system seem unfit to be used as the basis of OCFS2 DAX work:
1. ext2 (minimal use of fs/iomap/)
2. btrfs (minimal use of fs/iomap/)

## ext4 changes for v5.5 kernel

For example, in the 5.5rc1 release, Matthew Bobrowski and others made many ext4 changes to make additional use of iomap:

```
billh@ATCD45KDGM:~/linux$ git log --no-merges --date=short --format="%h %ad %<(25,trunc)%an %s" v5.4..HEAD fs/ext4/
c7df4a1ecb85 2019-11-11 Theodore Ts'o             ext4: work around deleting a file with i_nlink == 0 safely
4ea99936a163 2019-11-07 Theodore Ts'o             ext4: add more paranoia checking in ext4_expand_extra_isize handling
565333a1554d 2019-09-19 yangerkun                 ext4: fix a bug in ext4_wait_for_tail_page_commit
5500221ea1b7 2019-10-31 Gao Xiang                 ext4: bio_alloc with __GFP_DIRECT_RECLAIM never fails
ebc11f7b1f2a 2019-10-06 Chengguang Xu             ext4: code cleanup for get_next_id
f4c2d372b89a 2019-11-08 Jan Kara                  ext4: fix leak of quota reservations
1e1a76ed9a1c 2019-11-10 Olof Johansson            ext4: remove unused variable warning in parse_options()
196624e192f8 2019-10-22 Chandan Rajendra          ext4: Enable encryption for subpage-sized blocks
1f6071955278 2019-10-29 Eric Biggers              ext4: support STATX_ATTR_VERITY
4d06bfb97ecb 2019-11-06 Ritesh Harjani            ext4: Add error handling for io_end_vec struct allocation
b925acb8f83d 2019-10-24 Eric Biggers              ext4: add support for IV_INO_LBLK_64 encryption policies
83448bdfb597 2019-11-05 Jan Kara                  ext4: Reserve revoke credits for freed blocks
fdc3ef882a5d 2019-11-05 Jan Kara                  jbd2: Reserve space for revoke descriptor blocks
a9a8344ee171 2019-11-05 Jan Kara                  ext4, jbd2: Provide accessor function for handle credits
a413036791d0 2019-11-05 Jan Kara                  ext4: Provide function to handle transaction restarts
f2890730f829 2019-11-05 Jan Kara                  ext4: Avoid unnecessary revokes in ext4_alloc_branch()
6cb367c2d1f8 2019-11-05 Jan Kara                  ext4: Use ext4_journal_extend() instead of jbd2_journal_extend()
321238fbfb49 2019-11-05 Jan Kara                  ext4: Fix ext4_should_journal_data() for EA inodes
65db869c754e 2019-11-05 Jan Kara                  ext4: Fix credit estimate for final inode freeing
378f32bab371 2019-11-05 Matthew Bobrowski         ext4: introduce direct I/O write using iomap infrastructure
9b88f9fb0d2f 2019-11-05 Jan Kara                  ext4: Do not iput inode under running transaction
a9e26328adfa 2019-11-05 Jan Kara                  ext4: Move marking of handle as sync to ext4_add_nondir()
3eaf9cc62f44 2019-11-05 Matthew Bobrowski         ext4: update ext4_sync_file() to not use __generic_file_fsync()
0b9f230b94dd 2019-11-05 Matthew Bobrowski         ext4: move inode extension check out from ext4_iomap_alloc()
569342dc2485 2019-11-05 Matthew Bobrowski         ext4: move inode extension/truncate code out from ->iomap_end() callback
b1b4705d54ab 2019-11-05 Matthew Bobrowski         ext4: introduce direct I/O read using iomap infrastructure
09edf4d38195 2019-11-05 Matthew Bobrowski         ext4: introduce new callback for IOMAP_REPORT
f063db5ee989 2019-11-05 Matthew Bobrowski         ext4: split IOMAP_WRITE branch in ext4_iomap_begin() into helper
c8fdfe294187 2019-11-05 Matthew Bobrowski         ext4: move set iomap routines into a separate helper ext4_set_iomap()
2e9b51d78229 2019-11-05 Matthew Bobrowski         ext4: iomap that extends beyond EOF should be marked dirty
548feebec7e9 2019-11-05 Matthew Bobrowski         ext4: update direct I/O read lock pattern for IOCB_NOWAIT
53e5cca56795 2019-11-05 Matthew Bobrowski         ext4: reorder map.m_flags checks within ext4_iomap_begin()
7212b95e6151 2019-11-01 Jan Kara                  fs: Use dquot_load_quota_inode() from filesystems
1cbeab1b242d 2019-10-17 Iurii Zaikin              ext4: add kunit test for decoding extended timestamps
314999dcbca7 2019-06-03 Arnd Bergmann             fs: compat_ioctl: move FITRIM emulation into file systems
c33fbe8f673c 2019-10-16 Ritesh Harjani            ext4: Enable blocksize < pagesize for dioread_nolock
c8cc88163f40 2019-10-16 Ritesh Harjani            ext4: Add support for blocksize < pagesize in dioread_nolock
2943fdbc688e 2019-10-16 Ritesh Harjani            ext4: Refactor mpage_map_and_submit_buffers function
a00713ea982b 2019-10-16 Ritesh Harjani            ext4: Add API to bring in support for unwritten io_end_vec conversion
821ff38d192a 2019-10-16 Ritesh Harjani            ext4: keep uniform naming convention for io & io_end variables
c039b9979272 2019-10-18 Goldwyn Rodrigues         iomap: use a srcmap for a read-modify-write I/O
billh@ATCD45KDGM:~/linux$
```


