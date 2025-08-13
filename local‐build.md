## gradle build

### 로컬에서 gradlew.bat를 통해 빌드를 진행하는 방법

C:\lnc\workspace\lnc-ghalp-sv>gradlew.bat clean war

> Task :compileJava
Note: Some input files use or override a deprecated API.
Note: Recompile with -Xlint:deprecation for details.
Note: Some input files use unchecked or unsafe operations.
Note: Recompile with -Xlint:unchecked for details.

[Incubating] Problems report is available at: file:///C:/lnc/workspace/lnc-ghalp-sv/build/reports/problems/problems-report.html

BUILD SUCCESSFUL in 20s
4 actionable tasks: 4 executed
C:\lnc\workspace\lnc-ghalp-sv>

***

## scp

### scp 명령어로 서버에 파일을 전송하는 방법

C:\lnc\workspace\lnc-ghalp-sv>scp .\build\libs\lnc-ghalp-sv-0.0.1.war apuser@***.***.***.***:/wasapp/ghalp-svc/sv
The authenticity of host '***.***.***.*** (***.***.***.***)' can't be established.
ED25519 key fingerprint is SHA256:Xq1zJx2tneF6oOzhLx3peyxyobDZwjN9t3bU21ipo44.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
Warning: Permanently added '***.***.***.***' (ED25519) to the list of known hosts.
****************************************************************************
* SK should use information provided by HDG only for the business use      *
* contracted, and must not use the information for the use other than the  *
* purpose provided for.                                                    *
*                                                                          *
* SK shall provide information obtained and accumulated through the task   *
* of busienss outsourcing when asked by HDG.                               *
****************************************************************************
apuser@***.***.***.***'s password:
Permission denied, please try again.
apuser@***.***.***.***'s password:
lnc-ghalp-sv-0.0.1.war                                                                100%   93MB  11.0MB/s   00:08

***

## ssh-keygen

### 서버에 등록할 키를 생성하는 방법

C:\>ssh-keygen -t rsa -b 4096 -C "aircook@gmail.com"
Generating public/private rsa key pair.
Enter file in which to save the key (C:\Users\User/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in C:\Users\User/.ssh/id_rsa
Your public key has been saved in C:\Users\User/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:S/BCHMaTVDakXoA7OVGLAVtRIB/NLSyHfO0PzTGbF6s aircook@gmail.com
The key's randomart image is:
+---[RSA 4096]----+
|  oo*&B*=        |
|   =**@*o.o .    |
|  . oB*+.o = o   |
|    =o +o = o    |
|     oo So o     |
|       o .E      |
|        .        |
|                 |
|                 |
+----[SHA256]-----+

C:\>cd C:\Users\User/.ssh/

C:\Users\User\.ssh>dir
 Volume in drive C has no label.
 Volume Serial Number is D0A5-3978

 Directory of C:\Users\User\.ssh

2025-08-13  오후 02:44    <DIR>          .
2025-08-13  오후 02:44    <DIR>          ..
2025-08-13  오후 02:44             3,389 id_rsa
2025-08-13  오후 02:44               751 id_rsa.pub
2025-08-12  오후 06:59               840 known_hosts
2025-08-12  오후 06:58                96 known_hosts.old
               4 File(s)          5,076 bytes
               2 Dir(s)  66,417,078,272 bytes free

여러개의 키파일이 있고, 공개키를 등록하는것은 굉장히 간단합니다.
먼저, 계정 폴더로 이동 후 ".ssh/authorized_keys"을 열어주세요.
만약 없다면, 폴더와 파일을 생성해줍니다.

공개키를 여러개 등록할 경우에는 끝에 띄어쓰기 후 이어서 붙여주시면 됩니다.
줄바꿈시에도 작동하기는 하지만, 특정 터미널에서 읽지 못하는 경우가 있습니다.
그래서 띄어쓰기로 구분해주세요.

ssh-rsa 키값 test1 ssh-rsa 키값 test2 ssh-rsa 키값 계정명@DESKTOP-123456

대상서버의 
/app/apuser/.ssh/authorized_keys 파일에 id_rsa.pub에 기록된 공개키를 저장해준다.

***

## ssh

### ssh 명령어를 통해 서버에 명령을 내리는 방법

C:\>ssh apuser@***.***.***.*** "ls -al"
****************************************************************************
* SK should use information provided by HDG only for the business use      *
* contracted, and must not use the information for the use other than the  *
* purpose provided for.                                                    *
*                                                                          *
* SK shall provide information obtained and accumulated through the task   *
* of busienss outsourcing when asked by HDG.                               *
****************************************************************************
apuser@***.***.***.***'s password:
total 124
drwxr-xr-x 13 apuser services  4096 Aug 12 18:54 .
drwxr-xr-x 22 apuser services  4096 Aug  6 16:57 ..
-rw-------  1 apuser services 23569 Aug 11 18:14 .bash_history
-rwxr-xr-x  1 apuser services    18 Dec  4  2020 .bash_logout
-rwxr-xr-x  1 apuser services   141 Dec  4  2020 .bash_profile
-rwxr-xr-x  1 apuser services  1592 Jun 14 16:19 .bashrc
-rwxr-xr-x  1 apuser services   824 Sep 24  2024 .bashrc.20240925
-rwxr-xr-x  1 apuser services   966 Feb  3  2025 .bashrc.20250203
-rwxr-xr-x  1 apuser services  1510 Jun 14 16:17 .bashrc.20250614
-rwxr-xr-x  1 apuser services   376 Sep 11  2024 .bashrc.org
drwxr-xr-x  4 apuser services    29 Sep 11  2024 .cache
drwxr-xr-x  4 apuser services    33 Sep 13  2024 .config
drwxr-xr-x  3 apuser services    25 Sep 12  2024 .dbus
-rw-r--r--  1 apuser services  1124 Jun 13 23:03 dycjd.sql
-rwxr-xr-x  1 apuser services    16 Sep 10  2024 .esd_auth
-rw-rw-r--  1 apuser services   154 Oct  1  2024 .install4j
drwxr-xr-x 10 apuser services   126 Apr  2 18:12 install_file
drwxr-xr-x  3 apuser services    23 Feb 13 14:27 InstallShield
drwxr-xr-x  4 apuser services    37 Jul 16 10:21 .java
-rwxr-xr-x  1 apuser services   172 Feb  6  2020 .kshrc
drwxr-xr-x  2 apuser services   106 Dec  6  2024 png
-rwxr-xr-x  1 apuser services   170 Sep 24  2024 .rediscli_history
drwx------  2 apuser services    48 Jul 25 10:37 .ssh
drwxr-xr-x 17 apuser services  4096 Apr 28 20:10 .TIBCO
drwxr-xr-x  2 apuser services    47 Mar  5 20:29 .TIBCOEnvInfo
drwxr-xr-x  2 apuser services    24 Jul 17 13:26 .vim
-rwxr-xr-x  1 apuser services 29961 Aug  5 17:52 .viminfo
-rw-------  1 apuser services  2775 Aug 12 18:54 .Xauthority

