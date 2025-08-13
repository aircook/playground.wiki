## gradle build

### 로컬에서 gradlew.bat를 통해 빌드를 진행하는 방법

`C:\lnc\workspace\lnc-ghalp-sv>gradlew.bat clean war`

<img width="1512" height="347" alt="image" src="https://github.com/user-attachments/assets/702604bc-e91f-4c51-abbb-a7db4a11b13a" />

***

## scp

### scp 명령어로 서버에 파일을 전송하는 방법

`C:\lnc\workspace\lnc-ghalp-sv>scp .\build\libs\lnc-ghalp-sv-0.0.1.war apuser@***.***.***.***:/wasapp/ghalp-svc/sv`

<img width="1369" height="513" alt="image" src="https://github.com/user-attachments/assets/c842806c-01be-4e14-9f73-d6ee0f2d51dc" />


## ssh-keygen

### 서버에 등록할 키를 생성하는 방법

`C:\>ssh-keygen -t rsa -b 4096 -C "aircook@gmail.com"`

<img width="822" height="958" alt="image" src="https://github.com/user-attachments/assets/e5dfbaf1-dd68-40a3-8a13-15e18c3215e2" />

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

`C:\>ssh apuser@***.***.***.*** "ls -al"`

<img width="913" height="988" alt="image" src="https://github.com/user-attachments/assets/f74f06c6-4bd0-4d1d-90ff-9031e42315c2" />


