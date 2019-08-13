> Setup the pc after debian9 installed.

### Table of content
- Set apt source with `163` mirror
- Install Gnome Desktop System
- Generate ssh key for git server
- Upgrade the system theme
- Support Chinese Input
- Install Dev Tools
  - sudo
  - chrome
  - vscode
  - git & lsof
  - nvm & node & docker

--- 

#### 1) Set apt source with `163` mirror

    
    mv /etc/apt/sources.list /etc/apt/sources.list.bak && \
      echo "deb http://mirrors.163.com/debian/ stretch main non-free contrib" > /etc/apt/sources.list && \
      echo "deb http://mirrors.163.com/debian/ stretch-updates main non-free contrib" >> /etc/apt/sources.list && \
      echo "deb http://mirrors.163.com/debian/ stretch-backports main non-free contrib" >> /etc/apt/sources.list && \
      echo "deb-src http://mirrors.163.com/debian/ stretch main non-free contrib" >> /etc/apt/sources.list && \
      echo "deb-src http://mirrors.163.com/debian/ stretch-updates main non-free contrib" >> /etc/apt/sources.list && \
      echo "deb-src http://mirrors.163.com/debian/ stretch-backports main non-free contrib" >> /etc/apt/sources.list && \
      echo "deb http://mirrors.163.com/debian-security/ stretch/updates main non-free contrib" >> /etc/apt/sources.list && \
      echo "deb-src http://mirrors.163.com/debian-security/ stretch/updates main non-free contrib" >> /etc/apt/sources.list
    

    Or Aliyun Mirror:

    
    deb http://mirrors.aliyun.com/debian/ stretch main non-free contrib
    deb-src http://mirrors.aliyun.com/debian/ stretch main non-free contrib
    deb http://mirrors.aliyun.com/debian-security stretch/updates main
    deb-src http://mirrors.aliyun.com/debian-security stretch/updates main
    deb http://mirrors.aliyun.com/debian/ stretch-updates main non-free contrib
    deb-src http://mirrors.aliyun.com/debian/ stretch-updates main non-free contrib
    deb http://mirrors.aliyun.com/debian/ stretch-backports main non-free contrib
    deb-src http://mirrors.aliyun.com/debian/ stretch-backports main non-free contrib


若要使用https源，则需要执行apt-get install apt-transport-https，再执行apt-get update更新索引。
    
#### 2) Install Gnome Desktop System

  Run the command:
  ```sh
  $ apt-get install x-window-system-core gnome task-gnome-desktop -y
  ```
  Then run `startx` to enter GNOME desktop system.

  More detail at [here](https://www.zhangfangzhou.cn/how-to-enable-gnome-gui-root-login-in-debian9.html).

#### 3) Generate ssh key for git server

  ```sh
  $ ssh-keygen -t rsa -b 4096 -C "yfsoftcom@126.com"
  $ eval "$(ssh-agent -s)"
  $ cat ~/.ssh/id_rsa.pub
  ```
#### 4) Upgrade the system theme

  More detail at [here](https://www.cnblogs.com/OneFri/p/8308340.html).

#### 5) Support Chinese Input

  More detail at [here](https://www.fcitx-im.org/wiki/Configure_(Debian))

  ```sh
  $ apt-get install fcitx fcitx-tools \
     fcitx-config* fcitx-frontend* \
     fcitx-module* fcitx-ui-* presage -y
  $ apt-get remove fcitx-module-kimpanel -y
  $ apt-get install fcitx-googlepinyin -y
  $ apt autoremove
  ```

#### 6) Install Dev Tools

  - sudo
  
    ```sh
    $ apt install sudo && chmod u+w /etc/sudoers 
    $ vi(m) /etc/sudoers # add xxx ALL=(ALL) ALL for your account
    $ chmod u-w /etc/sudoers
    ```

  - chrome
 
    0. Download the `chrome` setup deb from [here](https://www.google.cn/chrome/)

    ```sh
    $ apt --fix-broken install && apt install libappindicator3-1
    $ cd ~/Downloads && dpkg -i google-chrome-stable_current_amd64.deb
    ```
  - vscode

    0. Download the `vscode` setup deb from [https://code.visualstudio.com/](https://code.visualstudio.com/)
  
    ```sh
    $ cd ~/Downloads && dpkg -i code_*
    ```
  - nvm & node & docker
  
    issues: use default user to run `docker ps` occure the error:
    ```bash
    Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.39/containers/json: dial unix /var/run/docker.sock: connect: permission denied
    ```

    we should add the $USER to the docker group.

    ```sh
    sudo groupadd docker     #添加docker用户组
    sudo gpasswd -a $USER docker     #将登陆用户加入到docker用户组中
    newgrp docker     #更新用户组
    docker ps    #测试docker命令是否可以使用sudo正常使用
    ```
    More detail at [https://www.cnblogs.com/informatics/p/8276172.html](https://www.cnblogs.com/informatics/p/8276172.html)
