---------------------linux 远程拷贝文件
从本地服务器复制到远程服务器

复制文件:

$scp local_file remote_username@remote_ip:remote_folder

$scp local_file remote_username@remote_ip:remote_file

$scp local_file remote_ip:remote_folder

$scp local_file remote_ip:remote_file

指定了用户名，命令执行后需要输入用户密码；如果不指定用户名，命令执行后需要输入用户名和密码；

复制目录:

$scp -r local_folder remote_username@remote_ip:remote_folder

$scp -r local_folder remote_ip:remote_folder

第1个指定了用户名，命令执行后需要输入用户密码； 第2个没有指定用户名，命令执行后需要输入用户名和密码；


---------------------linux 查找文件内容

从根目录开始查找所有扩展名为.log的文本文件，并找出包含”ERROR”的行

find / -type f -name "*.log" | xargs grep "ERROR"

例子：从当前目录开始查找所有扩展名为.in的文本文件，并找出包含”thermcontact”的行

find . -name "*.in" | xargs grep "thermcontact"

find 目录路径 -type f -name "*.*" | xargs grep "你需要找的字符"

---------------------linux 打包文件
打包(.tar):

  tar -cvf Pro.tar /home/lin/Pro   #将/home/lin/Pro文件夹下的所有文件打包成Pro.tar

打解包(.tar.gz)

  tar -cvzf firefox-3.0.3.tar.gz firefox       #将firefox文件夹打包为firefox-3.0.3.tar.gz

  tar -xvzf firefox-3.0.3.tar.gz

打解包(.tar.bz2)

  tar -cvjf firefox-3.0.3.tar.bz2  firefox/    #将firefox文件夹打包为firefox-3.0.3.tar.bz2

  tar -xvjf firefox-3.0.3.tar.bz2

参数说明：

c   创建新的档案文件。如果用户想备份一个目录或是一些文件，就要选择这个选项。

x   从档案文件中释放文件。

v   详细报告tar处理的文件信息。如无此选项，tar不报告文件信息。

z   用gzip来压缩/解压缩文件，加上该选项后可以将档案文件进行压缩，但还原时也一定要使用该选项进行解压缩。

f   使用档案文件或设备，这个选项通常是必选的。

---------------------What is the Linux command to check the server OS and its version?

$ uname -a

Linux localhost 3.11.0-3-generic #8-Ubuntu SMP Fri Aug 23 16:49:15 UTC 2013 x86_64 x86_64 x86_64 GNU/Linux

$ lsb_release -a

No LSB modules are available.

Distributor ID: Ubuntu

Description:    Ubuntu Saucy Salamander (development branch)

Release:    13.10

Codename:   saucy

$ cat /etc/lsb-release 

DISTRIB_ID=Ubuntu

DISTRIB_RELEASE=13.10

DISTRIB_CODENAME=saucy

DISTRIB_DESCRIPTION="Ubuntu Saucy Salamander (development branch)"

$ cat /etc/issue.net

Ubuntu Saucy Salamander (development branch)

$ cat /etc/debian_version 

wheezy/sid

