> Setup the pc after debian9 installed.

### Table of content
- Set apt source with `163` mirror
- Install Gnome Desktop System
- Generate ssh key for git server
- Upgrade the system theme
- Support Chinese Input
- Install Dev Tools
  - chrome
  - vscode
  - git & lsof
  - nvm & node & docker

--- 

#### 1) Set apt source with `163` mirror

#### 2) Install Gnome Desktop System

  Run the command:
  ```sh
  $ apt-get install x-window-system-core gnome task-gnome-desktop -y
  ```
  Then run `startx` to enter GNOME desktop system.

  More detail at [here](https://www.zhangfangzhou.cn/how-to-enable-gnome-gui-root-login-in-debian9.html).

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

