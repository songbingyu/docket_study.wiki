
 1.  centos 7.2 对 user namespace 支持有问题, clone 时候使用 CLONE_NEWUSER 会出现 Invalid argument错误  

  ## 系统环境： 
   > **uname -a**  
   >    Linux iZ28pwewuw6Z 3.10.0-327.36.1.el7.x86_64 #1 SMP Sun Sep 18 13:04:29 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux  
   > **cat /etc/centos-release**   
   >   CentOS Linux release 7.2.1511 (Core)  
 
  ## 目前暂时没找到解决方案
