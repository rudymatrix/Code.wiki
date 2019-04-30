参考链接：

https://support.microsoft.com/en-us

---------------------add remote---------------------------------

Step1: net localgroup "Remote Desktop Users" 

Step2: net localgroup "Power Users" CORP\%username% /add

Step3: net localgroup "Remote Desktop Users" CORP\%username% /add

Step4: net localgroup "Remote Desktop Users" 

------------To share a folder or a drive by using a command line------------

net share <sharename=drive:path>

-----------example: For example, to share a folder named myshare located on drive C, in the path C:\TestDir, type:

net share myshare=C:\TestDir

------------start/stop oracle service----------------------

Manual a Windows service from the command line:  sc config "OracleServiceORCL"  start= demand

net start OracleServiceORCL

net stop OracleServiceORCL

-----------win 7 Using NETSH to Open TCP and UDP Ports

rem Open UDP Port 138 inbound and outbound

netsh advfirewall firewall add rule name="NetBIOS UDP Port 1522" dir=in action=allow protocol=UDP localport=1522

netsh advfirewall firewall add rule name="NetBIOS UDP Port 1522" dir=out action=allow protocol=UDP localport=1522


rem Open TCP Port 139 inbound and outbound

netsh advfirewall firewall add rule name="NetBIOS TCP Port 1522" dir=in action=allow protocol=TCP localport=1522

netsh advfirewall firewall add rule name="NetBIOS TCP Port 1522" dir=out action=allow protocol=TCP localport=1522

-----------Grant files----------------------------------------------------------------------------------------

You can use it as follows:

CACLS files /e /p {USERNAME}:{PERMISSION}

Where,

    /p : Set new permission

    /e : Edit permission and kept old permission as it is i.e. edit ACL instead of replacing it.

    {USERNAME} : Name of user

    {PERMISSION} : Permission can be:

        R – Read

        W – Write

        C – Change (write)

        F – Full control

For example grant Rocky Full (F) control with following command (type at Windows command prompt):

C:> CACLS files /e /p rocky:f

Read complete help by typing following command:

C:> cacls /?

-----------example:

CACLS tnsnames.ora /e /p youusername:f

-----------Grant floder---------------------------------------------------------------------------------------

As of Vista, cacls is deprecated. Here's the first couple of help lines:

C:\>cacls

NOTE: Cacls is now deprecated, please use Icacls.

Displays or modifies access control lists (ACLs) of files

You should use icacls instead. This is how you grant John full control over D:\test folder and all its subfolders:

C:\>icacls "D:\test" /grant John:(OI)(CI)F /T

According do MS documentation:

    F = Full Control

    CI = Container Inherit - This flag indicates that subordinate containers will inherit this ACE.

    OI = Object Inherit - This flag indicates that subordinate files will inherit the ACE.

    /T = Apply recursively to existing files and sub-folders. (OI and CI only apply to new files and sub-folders). 

For complete documentation, you may run "icacls" with no arguments or see the Microsoft documentation here and here

--example:

icacls "C:\Testdir" /grant yourusername:(OI)(CI)F /T