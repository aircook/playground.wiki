## gradle build

### 로컬에서 gradlew.bat를 통해 빌드를 진행하는 방법

`C:\foo\workspace\foo-bar-sv>gradlew.bat clean war`

<img width="1064" height="364" alt="image" src="https://github.com/user-attachments/assets/5217cc2e-90f8-4bd6-8036-19bda4ec1a87" />

***

## scp

### scp 명령어로 서버에 파일을 전송하는 방법

`C:\foo\workspace\foo-bar-sv>scp .\build\libs\foo-bar-sv-0.0.1.war user@***.***.***.***:/wasapp/bar-svc/sv`

<img width="1068" height="511" alt="image" src="https://github.com/user-attachments/assets/7536d144-2ef5-49c0-8f3b-13e1343331e9" />

***

## ssh-keygen

### 서버에 등록할 키를 생성하는 방법

`C:\>ssh-keygen -t rsa -b 4096 -C "aircook@gmail.com"`

<img width="1065" height="966" alt="image" src="https://github.com/user-attachments/assets/4b447b93-6198-4382-91c7-98a82c3c225d" />

여러개의 키파일이 있고, 공개키를 등록하는것은 굉장히 간단합니다.
먼저, 계정 폴더로 이동 후 ".ssh/authorized_keys"을 열어주세요.
만약 없다면, 폴더와 파일을 생성해줍니다.

공개키를 여러개 등록할 경우에는 끝에 띄어쓰기 후 이어서 붙여주시면 됩니다.
줄바꿈시에도 작동하기는 하지만, 특정 터미널에서 읽지 못하는 경우가 있습니다.
그래서 띄어쓰기로 구분해주세요.

ssh-rsa 키값 test1 ssh-rsa 키값 test2 ssh-rsa 키값 계정명@DESKTOP-123456

대상서버의 
/app/user/.ssh/authorized_keys 파일에 id_rsa.pub에 기록된 공개키를 저장해준다.

***

## ssh

### ssh 명령어를 통해 서버에 명령을 내리는 방법

`C:\>ssh user@***.***.***.*** "ls -al"`

<img width="1069" height="991" alt="image" src="https://github.com/user-attachments/assets/cc910e30-449d-44ce-84e6-1935d80872c0" />

ssh 공개키를 서버에 등록하면 password를 물어보지 않음