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