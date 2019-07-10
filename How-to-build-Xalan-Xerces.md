C++( Xalan.exe是来自Xalan项目):

All in URL: https://www-eu.apache.org/dist/

C++ URL:  xalan_c-1.11-src.zip and xerces-c-Xerces-C_3_1_1.zip

Xalan地址：

https://xml.apache.org/xalan-c/index.html

Xerces地址：

https://xerces.apache.org/xerces-c/ 

Github地址:

https://github.com/apache/xalan-c/releases

https://github.com/apache/xerces-c/releases

C++ SVN:

https://svn.apache.org/repos/asf/xerces/c/tags/

https://svn.apache.org/repos/asf/xalan/c/tags/

JAVA URL:  The Xalan-Java Version 2.7.2 has been tested with Xerces-Java 2.11.0.

Github地址

https://github.com/apache/xalan-j/releases

https://github.com/apache/xerces2-j/releases


JAVA SVN:

https://svn.apache.org/repos/asf/xerces/java/tags/

https://svn.apache.org/repos/asf/xalan/java/tags/


-----------------------------------------C++ build step:

Current build source version:

https://github.com/apache/xalan-c/releases/tag/Xalan-C_1_11_0

https://github.com/apache/xerces-c/releases/tag/Xerces-C_3_1_1

NOTICE:

https://stackoverflow.com/questions/10673827/how-do-you-build-xalan-c-with-visual-studio-2010

-----------------------------------------JAVA build step:

Current build version:

https://github.com/apache/xerces2-j/releases/tag/Xerces-J_2_11_0

https://github.com/apache/xalan-j/releases/tag/xalan-j_2_7_2

--show JAR usage command:

java -jar xalan.jar
    
--simple test

java -classpath serializer.jar -jar xalan.jar -IN foo.xml -XSL foo.xsl -OUT foo.out

Build Xecres and Xalan on local PC :

https://stackoverflow.com/questions/28580000/how-to-build-xerces-j-2-11-with-an-up-to-date-jvm

Issue fix:
https://bz.apache.org/bugzilla/show_bug.cgi?id=7848

