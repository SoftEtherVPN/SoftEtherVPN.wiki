SoftEther VPN Developers Guideline (DRAFT, under discussion, written by Daiyuu Nobori 2017/12/06)

Any new codes are subject to the following guideline.

* MUST keep source-code level support for both gcc and Microsoft Visual C++. Do not use any syntax which occurs compile error. Using macros to absorb the compiler difference is OK.

* MUST support both UNIX and Windows. In order to realize it, the codes must support both gcc and Microsoft Visual C++. Do not use any new feature which these compilers do not support. Microsoft Visual C++ 2008 is the latest version to support Windows 9x and Windows NT 4.x binary linking.

* MUST support Microsoft Visual C++ 2008. Microsoft Visual C++ 2008 is the latest version to support Windows 9x and Windows NT 4.x binary linking. It is OK to add new Visual Studio's solution files (e.g. for Visual Studio 2017). In such a case, there must be dual solution files for both Visual C++ 2008 and the latest Visual Studio.

* MUST support gcc 2.x. Some users need to compile an embedding binary for a specific Linux hardware, which cross compilers are only gcc 2.x.

* MUST use C language. Do not use C++ language except a very limited situation (e.g. requirements to call Win32 COM API).

* MUST support OpenSSL versions between 1.0.2 to the latest version. Developers must perform test with both 1.0.2 and the latest version before Pull Request.

* MUST support all operating systems which are listed on http://www.softether.org/3-spec#Requirements. The source code always must keep cross platform compatibility. Do not abolish the support for Windows 9x / NT 4.0. There are some users still using SoftEther VPN with these legacy OSes for industrial purpose (e.g. control system).

* MUST keep backward compatibility and upward compatibility to SoftEther VPN Stable Edition.

* MUST NOT remove any features from the current SoftEther VPN in the default configuration setting. It is OK to add an opt-out configuration to turn off a specific feature in the configuration file.

* MUST support the configuration file which are saved by previous versions of SoftEther VPN.

* MUST NOT add any new required external programs / libraries. Penetrate the principle that SoftEther VPN doesn't depend on any external dependencies except a very limited exceptions.

* MUST NOT add any memory leaks / resource leaks. Developers must validate if there are no memory leaks / resource leaks using valgrind or other tools.

* MUST support both IPv4 and IPv6 on new features.

* MUST NOT remove IPv6 support from the current code.

* MUST NOT add any crash bug / vulnerability.

* MUST NOT have any copyright-infringed / patented contents.




