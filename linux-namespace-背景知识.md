## linux nmaespace 简介

Linux Namespaces是一种轻量级的虚拟化形式。操作系统在内存，CPU上，已经使用了虚拟化的技术，让每个进程都认为是自己独占了内存和CPU。但像存储，磁盘，信号等，一些资源，操作系统并没有将其隔离开。

namespace则是将这类资源也隔离开来。使得进程只能看到自己的资源视图。这个功能加上Cgroup，就可以实现一个轻量级的虚拟机。这对于提高主机资源利用率很有用。如果说KVM这类虚拟机是为了隔离，而容器技术更多是为了共享。

## linux namespace 分类
* mnt

     mount namespaces control mount points. Upon creation the mounts from the current mount namespace are copied to the new namespace, but mount points created afterwards do not propagate between namespaces (using shared subtrees, it is possible to propagate mount points between namespaces[2]).
The mount namespace kind was th1. e first one to be introduced, at a time nobody thought of other namespaces, that's why its clone flag is CLONE_NEWNS.
* pid

   assigns each process a new PID, allows for a different init process (inside of this namespace).
process get a PID and can be seen from process in the parent namespace too.
can be nested
aids in process migration between different hosts
* net

   cannot be nested, each netns is attached to a userns
   The whole network stack

* ipc

   System V IPC identifiers
   POSIX message queue filesystem

* uts

  hostname
  domainname

* user

  uids and gids
  Permissions for namespace of the other kinds are checked in the user namespace, they got created in.

## linux namespace 的实现
