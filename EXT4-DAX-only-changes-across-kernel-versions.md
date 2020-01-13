## Path to expanding OCFS2 DAX by apply the series of ext4 DAX patches to OCFS2.

## commit added between v3.19 to v4.0   dates 2015-02-08 to 2015-04-12   total commits 13   dax commits 1
commit category | commit hash | commit date | author name | subject | current status
----------------|-------------|-------------|-------------|---------|---------------
**dax** | [923ae0ff9250](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=923ae0ff9250430133b3310fe62c47538cf1cbc1) | 2015-02-16 | Ross Zwisler | ext4: add DAX functionality | **In process of adding this patch to OCFS2**

## commit added between v4.0 to v4.1   dates 2015-04-12 to 2015-06-21   total commits 60   dax commits 3
commit category | commit hash | commit date | author name | subject | current status
----------------|-------------|-------------|-------------|---------|---------------
**dax** | [be64f884bed7](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=be64f884bed729b5d127db6a737155a4e514d286) | 2015-04-15 | Boaz Harrosh | dax: unify ext2/4_{dax,}_file_operations | **In process of adding this patch to OCFS2**
**dax** | [0e3b210ce172](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=0e3b210ce1722168227cb3bc7746256d0c0afece) | 2015-04-15 | Boaz Harrosh | dax: use pfn_mkwrite to update c/mtime + freeze protection
**dax** | [a95cd6311512](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a95cd6311512bd954e88684eb39373f7f4b0a984) | 2015-04-11 | Omar Sandoval | Remove rw from dax_{do_,}io()

## commit added between v4.1 to v4.2   dates 2015-06-21 to 2015-08-30   total commits 59   dax commits 1
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [e842f2903908](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e842f2903908934187af7232fb5b21da527d1757) | 2015-06-04 | Dave Chinner | dax: don't abuse get_block mapping for endio callbacks

## commit added between v4.2 to v4.3   dates 2015-08-30 to 2015-11-01   total commits 29   dax commits 4
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [01a33b4ace68](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=01a33b4ace68bc35679a347f21d5ed6e222e30dc) | 2015-09-08 | Matthew Wilcox | ext4: start transaction before calling into DAX
**dax** | [ed923b5776a2](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ed923b5776a2d2e949bd5b20f3956d68f3c826b7) | 2015-09-08 | Matthew Wilcox | ext4: add ext4_get_block_dax()
**dax** | [e676a4c19165](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e676a4c191653787c3fe851fe3b9f1f33d49dac2) | 2015-09-08 | Matthew Wilcox | ext4: use ext4_get_block_write() for DAX
**dax** | [c94c2acf84dc](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=c94c2acf84dc16cf4b989bb0bc849785b7ff52f5) | 2015-09-08 | Matthew Wilcox | dax: move DAX-related functions to a new header

## commit added between v4.3 to v4.4   dates 2015-11-01 to 2016-01-10   total commits 34   dax commits 1
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [ef83b6e8f40b](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ef83b6e8f40bb24b92ad73b5889732346e54a793) | 2015-11-16 | Dan Williams | ext2, ext4: warn when mounting with dax enabled

## commit added between v4.4 to v4.5   dates 2016-01-10 to 2016-03-13   total commits 39   dax commits 6
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [1e9d180ba39f](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1e9d180ba39f42e8ca4a808baef3a3ef034b1c2c) | 2016-02-27 | Ross Zwisler | ext2, ext4: fix issue with missing journal entry in ext4_dax_mkwrite()
**dax** | [7f6d5b529b7d](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7f6d5b529b7dfe2fca30cbf4bc81e16575090025) | 2016-02-27 | Ross Zwisler | dax: move writeback calls into the filesystems
**dax** | [73f34a5e2ced](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=73f34a5e2ceddfca27c999c170620e6354aaf6d7) | 2016-02-27 | Ross Zwisler | ext4: online defrag not supported with DAX
**dax** | [0a6cf9137ded](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=0a6cf9137ded4856b41910a4336677ee0ffa6736) | 2016-02-27 | Ross Zwisler | ext2, ext4: only set S_DAX for regular inodes
**dax** | [d5be7a03b002](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d5be7a03b002a0faec136687ec03dbee6c579930) | 2016-01-22 | Ross Zwisler | ext4: call dax_pfn_mkwrite() for DAX fsync/msync
**dax** | [ba5843f51d46](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ba5843f51d468644b094674c0317c9ab95632caa) | 2015-12-07 | Jan Kara | ext4: use pre-zeroed blocks for DAX page faults

## commit added between v4.5 to v4.6   dates 2016-03-13 to 2016-05-15   total commits 47   dax commits 2
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [e84dfbe2bf17](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e84dfbe2bf170c626778079e5b94435b05b8d572) | 2016-04-01 | Jan Kara | ext4: retry block allocation for failed DIO and DAX writes
**dax** | [e3fb8eb14eaf](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e3fb8eb14eafd2847c04cf48b52a705c36f4db98) | 2016-03-09 | Jan Kara | ext4: cleanup handling of bh->b_state in DAX mmap

## commit added between v4.6 to v4.7   dates 2016-05-15 to 2016-07-24   total commits 32   dax commits 4
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [87eefeb4e80b](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=87eefeb4e80b1526be83e670a08d059a003b7d0e) | 2016-05-17 | Toshi Kani | ext4: Add alignment check for DAX mount
**dax** | [02fbd139759f](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=02fbd139759feb1f331cebd858523b5d774082e6) | 2016-05-16 | Jan Kara | dax: Remove complete_unwritten argument
**dax** | [12735f881952](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=12735f881952c32b31bc4e433768f18489f79ec9) | 2016-05-13 | Jan Kara | ext4: pre-zero allocated blocks for DAX IO
**dax** | [7cb476f834d0](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7cb476f834d0dc2092e04eeafe9cbe509f6380eb) | 2016-05-13 | Jan Kara | ext4: handle transient ENOSPC properly for DAX

## commit added between v4.7 to v4.8   dates 2016-07-24 to 2016-10-02   total commits 30   dax commits 1
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [6b524995a71d](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6b524995a71d49ae032dba308d117dbf2a18d175) | 2016-07-26 | Ross Zwisler | dax: remote unused fault wrappers

## commit added between v4.8 to v4.9   dates 2016-10-02 to 2016-12-11   total commits 42   dax commits 1
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [cca32b7eeb4e](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cca32b7eeb4ea24fa6596650e06279ad9130af98) | 2016-09-22 | Ross Zwisler | ext4: allow DAX writeback for hole punch

## commit added between v4.9 to v4.10   dates 2016-12-11 to 2017-02-19   total commits 54   dax commits 11
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [6affb9d7b137](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6affb9d7b137fc93d86c926a5587e77b8bc64255) | 2017-01-24 | Ross Zwisler | dax: fix build warnings with FS_DAX and !FS_IOMAP
**dax** | [1db175428ee3](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1db175428ee374489448361213e9c3b749d14900) | 2016-12-26 | Jan Kara | ext4: Simplify DAX fault path
**dax** | [4f5a763c9a0d](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4f5a763c9a0d4b179064d51dddde8421fdbb76c7) | 2016-11-22 | Jan Kara | ext4: Add select for CONFIG_FS_IOMAP
**dax** | [0bd2d5ec3d76](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=0bd2d5ec3d7655a849928f04597a0ceea0329176) | 2016-11-20 | Jan Kara | ext4: rip out DAX handling from direct IO path
**dax** | [e2ae766c1b03](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e2ae766c1b030271b5099b25674e2131d1d1e8c1) | 2016-11-20 | Jan Kara | ext4: convert DAX faults to iomap infrastructure
**dax** | [96f8ba3dd632](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=96f8ba3dd632aff684cc7c67d9f4af435be0341c) | 2016-11-20 | Jan Kara | ext4: avoid split extents for DAX writes
**dax** | [776722e85d3b](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=776722e85d3b0936253ecc3d14db4fba37f191ba) | 2016-11-20 | Jan Kara | ext4: DAX iomap write support
**dax** | [47e6935136b1](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=47e6935136b1f9fbda59cd929409f8e7cee4a1e4) | 2016-11-20 | Jan Kara | ext4: use iomap for zeroing blocks in DAX mode
**dax** | [364443cbcfe7](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=364443cbcfe70f927b6a0dc0d410b4d4318bc1ca) | 2016-11-20 | Jan Kara | ext4: convert DAX reads to iomap infrastructure
**dax** | [a3caa24b7037](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a3caa24b703794507bf2e0a68bdc800b90f5e70b) | 2016-11-20 | Jan Kara | ext4: only set S_DAX if DAX is really supported
**dax** | [547edce3ba23](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=547edce3ba234a5161c6e1f4389f4a0d2f8451aa) | 2016-11-08 | Ross Zwisler | ext4: tell DAX the size of allocation holes

## commit added between v4.10 to v4.11   dates 2017-02-19 to 2017-04-30   total commits 45   dax commits 5
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [a2d581675d48](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a2d581675d485eb7188f521f36efc114639a3096) | 2017-02-24 | Dave Jiang | mm,fs,dax: change ->pmd_fault to ->huge_fault
**dax** | [f42003917b45](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f42003917b4569a2f4f0c79c35e1e3df2859f81a) | 2017-02-22 | Dave Jiang | mm, dax: change pmd_fault() to take only vmf parameter
**dax** | [d8a849e1bc12](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d8a849e1bc123790bbbf1facba94452a3aef5736) | 2017-02-22 | Dave Jiang | mm, dax: make pmd_fault() and friends be the same as fault()
**dax** | [ff5462e39ca1](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ff5462e39ca1d27e530d088c4e38741fd9cddad4) | 2017-02-08 | Christoph Hellwig | ext4: fix DAX write locking
**dax** | [8ff6daa17b6a](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=8ff6daa17b6a64e59bbabaa116b9bd854fa4da1f) | 2017-01-30 | Christoph Hellwig | iomap: constify struct iomap_ops

## commit added between v4.11 to v4.12   dates 2017-04-30 to 2017-07-02   total commits 38   dax commits 4
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [f5705aa8cfed](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f5705aa8cfed142d980ecac12bee0d81b756479e) | 2017-05-13 | Dan Williams | dax, xfs, ext4: compile out iomap-dax paths in the FS_DAX=n case
**dax** | [fb26a1cbed8c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fb26a1cbed8c90025572d48bc9eabe59f7571e88) | 2017-05-12 | Jan Kara | ext4: return to starting transaction in ext4_dax_huge_fault()
**dax** | [ef51042472f5](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ef51042472f55b325fd7f2b26a2e29fd89757234) | 2017-05-08 | Dan Williams | block, dax: move "select DAX" from BLOCK to FS_DAX
**dax** | [fa5d932c323e](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fa5d932c323e8e0d9b24b3517997d15b36d1607d) | 2017-04-25 | Dan Williams | ext2, ext4, xfs: retrieve dax_device for iomap operations

## commit added between v4.12 to v4.13   dates 2017-07-02 to 2017-09-03   total commits 74   dax commits 0
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------

## commit added between v4.13 to v4.14   dates 2017-09-03 to 2017-11-12   total commits 27   dax commits 3
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [91d25ba8a6b0](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=91d25ba8a6b0d810dc844cebeedc53029118ce3e) | 2017-09-06 | Ross Zwisler | dax: use common 4k zero page for dax mmap reads
**dax** | [5e405595e5bf](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5e405595e5bf4c09fab9ca1e7dbe5b62872757b5) | 2017-08-31 | Dan Williams | ext4: perform dax_device lookup at mount
**dax** | [fd96b8da68d3](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fd96b8da68d32a9403726db09b229f4b5ac849c7) | 2017-08-24 | Randy Dodgen | ext4: fix fault handling when mounted with -o dax,ro

## commit added between v4.14 to v4.15   dates 2017-11-12 to 2018-01-28   total commits 36   dax commits 11
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [aaa422c4c3f6](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=aaa422c4c3f6ee958ea9d6c9260ac40f90a3f4e9) | 2017-11-13 | Dan Williams | fs, dax: unify IOMAP_F_DIRTY read vs write handling policy in the dax core
**dax** | [b8a6176c214c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b8a6176c214cf9aa2679131ed7e4515cddaadc33) | 2017-11-03 | Jan Kara | ext4: Support for synchronous DAX faults
**dax** | [497f6926d880](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=497f6926d880c57f65bf7c3f1086526fa774c55e) | 2017-11-03 | Jan Kara | ext4: Simplify error handling in ext4_dax_huge_fault()
**dax** | [9a0dd4225143](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=9a0dd42251439de635088b97533109a935864a84) | 2017-11-03 | Jan Kara | dax: Allow dax_iomap_fault() to return pfn
**dax** | [6642586b3e5f](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6642586b3e5f9e0b559d20352d8d42ad84224d1f) | 2017-10-12 | Ross Zwisler | ext4: add ext4_should_use_dax()
**dax** | [7d3e06a8dae8](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7d3e06a8dae893a0df2777543980dc62eff61b59) | 2017-10-12 | Ross Zwisler | ext4: add sanity check for encryption + DAX
**dax** | [e9072d859df3](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e9072d859df3e0f2c3ba450f0d1739595c2d5d13) | 2017-10-12 | Ross Zwisler | ext4: prevent data corruption with journaling + DAX
**dax** | [559db4c6d784](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=559db4c6d784ceedc2a5418ced4d357cb843e221) | 2017-10-12 | Ross Zwisler | ext4: prevent data corruption with inline data + DAX
**dax** | [545052e9e35a](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=545052e9e35a34af95d2e870ac3fe2894376e6e9) | 2017-10-01 | Christoph Hellwig | ext4: Switch to iomap for SEEK_HOLE / SEEK_DATA
**dax** | [7046ae35329f](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7046ae35329f6d3cd39ae22d96d9525e45e748f2) | 2017-10-01 | Andreas Gruenbacher | ext4: Add iomap support for inline data
**dax** | [19fe5f643f89](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=19fe5f643f89f29c1a16bc474d91506b0e9a6232) | 2017-10-01 | Andreas Gruenbacher | iomap: Switch from blkno to disk offset

## commit added between v4.15 to v4.16   dates 2018-01-28 to 2018-04-01   total commits 21   dax commits 3
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [24f3478d664b](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=24f3478d664b1eaa6f8860d3aa521aebe51b2a62) | 2018-01-19 | Dan Williams | ext4: auto disable dax instead of failing mount
**dax** | [22446423108f](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=22446423108f3687167c9fdc080e6f21dd784d18) | 2018-01-07 | Jan Kara | ext4: fix ENOSPC handling in DAX page fault handler
**dax** | [c0b246259792](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=c0b24625979284dd212423320fe1c84fe244ed7f) | 2018-01-07 | Jan Kara | dax: pass detailed error code from dax_iomap_fault()

## commit added between v4.16 to v4.17   dates 2018-04-01 to 2018-06-03   total commits 33   dax commits 2
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [5f0663bb4a64](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5f0663bb4a64f588f0a2dd6d1be68d40f9af0086) | 2018-03-30 | Dan Williams | ext4, dax: introduce ext4_dax_aops
**dax** | [fe23cb65c2c3](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fe23cb65c2c394ea306f3714a17d46ab2e6a0af1) | 2018-03-22 | Jiri Slaby | ext4: fix offset overflow on 32-bit archs in ext4_iomap_begin()

## commit added between v4.17 to v4.18   dates 2018-06-03 to 2018-08-12   total commits 49   dax commits 3
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [19319b53210c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=19319b53210c6b89c375cf395c08f156cccd83ea) | 2018-06-01 | Christoph Hellwig | iomap: inline data should be an iomap type, not a flag
**dax** | [80660f20252d](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=80660f20252d6f76c9f203874ad7c7a4a8508cf8) | 2018-05-31 | Dave Jiang | dax: change bdev_dax_supported() to support boolean returns
**dax** | [ba23cba9b3bd](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ba23cba9b3bdc967aabdc6ff1e3e9b11ce05bb4f) | 2018-05-31 | Darrick J. Wong | fs: allow per-device dax status checking for filesystems

## commit added between v4.18 to v4.19   dates 2018-08-12 to 2018-10-22   total commits 31   dax commits 4
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [cce6c9f7e602](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cce6c9f7e6029caee45c459db5b3e78fec6973cb) | 2018-09-15 | Toshi Kani | ext4, dax: set ext4_dax_aops for dax files
**dax** | [94dbb63117e8](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=94dbb63117e82253c9592816aa4465f0a9c94850) | 2018-09-15 | Toshi Kani | ext4, dax: add ext4_bmap to ext4_dax_aops
**dax** | [e1fb4a086495](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e1fb4a0864958fac2fb1b23f9f4562a9f90e3e8f) | 2018-08-17 | Dave Jiang | dax: remove VM_MIXEDMAP for fsdax and device dax
**dax** | [430657b6be89](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=430657b6be896db57d974375cc499ca212c7f01d) | 2018-07-29 | Ross Zwisler | ext4: handle layout changes to pinned DAX mappings

## commit added between v4.19 to v4.20   dates 2018-10-22 to 2018-12-23   total commits 38   dax commits 0
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------

## commit added between v4.20 to v5.0   dates 2018-12-23 to 2019-03-03   total commits 21   dax commits 1
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------
**dax** | [361d24d40657](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=361d24d40657d27bf9ba99a961e04171181b9719) | 2018-12-04 | Eric Sandeen | ext4: hard fail dax mount on unsupported devices

## commit added between v5.0 to v5.1   dates 2019-03-03 to 2019-05-05   total commits 29   dax commits 0
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------

## commit added between v5.1 to v5.2   dates 2019-05-05 to 2019-07-07   total commits 33   dax commits 0
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------

## commit added between v5.2 to v5.3   dates 2019-07-07 to 2019-09-15   total commits 28   dax commits 0
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------

## commit added between v5.3 to v5.4   dates 2019-09-15 to 2019-11-24   total commits 22   dax commits 0
commit category | commit hash | commit date | author name | subject
----------------|-------------|-------------|-------------|--------

