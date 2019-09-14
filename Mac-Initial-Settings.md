# Mac Initial Settings

Keyboard notation examples :

- `Control + b, c`는 `Control` 키를 누른 상태에서 `b`를 누르고, `Control` 키와 `b`에서 손을 뗀 후 `c`를 눌러라는 의미
- `Control + b, Control + c`는 `Control` 키를 누른 상태에서 `b`를 누르고, `b`에서 손을 뗀 후 `c`를 눌러라는 의미

## System Preferences

언어 우선순위를 영어, 한국어 순서로 변경 :

- `Language & Region` > `Preferred languages` : English > 한국어 (드래그로 순서 조정)
- locale 설정 때문에 오류가 발생하는 걸 방지
- 영어 에러가 구글검색이 잘됨

Security :

- `Security & Privacy` > `General` > `Require password` : select `immediately`
- `Security & Privacy` > `General` > `Show a message when the screen is locked` : input phone number, name, etc

Bluetooth :

- `Bluetooth` : check `Show Bluetooth in menu bar`

Keyboard :

- `Keyboard` > `Text` : disable all automatic and smart options
- `Keyboard` > `Keyboard` : check `Use F1, F2, etc. keys as standard function keys` (only for non-touch-bar model macbook)

Trackpad :

- `Trackpad` > `Point & Click` > `Tab to click` : Enable
- `Accessibility` > `Mouse & Trackpad` > `Trackpad options...` : check `Enable dragging` > select `three finger drag`

Display :

- `Display` > `Display` : check `Show mirroring options in the menu bar when available`

Dark menu bar :

- `General` > `Use dark menu bar and Dock` : Enable

Scroll bar :

- `General` > `Show scroll bars` : select `Always`

Screen Saver :

- `Desktop & Screen Saver` > `Screen Saver` > Start after : `10 Minutes`

Evergy Saver :

- `Evergy Saver` > `Power Adapter` > check `Prevent computer from sleeping automatically when the display is off`

Sound :

- `Sound` > `Sound Effects` : check `Show volume in menu bar`

Dock :

- `Dock` > scroll `Size` to resize dock
- `Dock` > check `Automatically hide and show Dock`

Spotlight :

- `Spotlight` > `Search Results` > uncheck unneccessary search results

Siri :

- `Siri` > uncheck `Enable Ask Siri`

Date and Time :

- `Date & Time` > `Clock` > `Time options` > check `Digital`, `Display the time with second`, `Use a 24-hour clock`
- `Date & Time` > `Clock` > `Date options` > check `Show the day of the week`, `Show date`

## Finder Preferences

- `General` > `New Finder windows show` : your home directory
- `Advanced` > `Show all filename extensions` : Enable
- `Advanced` > When performing a search : select `Search the Current Folder`
- `Sidebar` > `Favorites` > check your home directory and others you want to add sidebar
- `Tags` > uncheck all tags
- Menu > `View` > `as List` > Secondary Click (Context menu) in Finder window > Click `Use as Defaults` Button
- Secondary Click (Context menu) in Finder window > `Show View Options` > check `Calculate all sizes` > Click `Use as Defaults` Button
- Secondary Click (Context menu) in Finder window > `Show View Options` > check `Show Library Folder` > Click `Use as Defaults` Button

## Install Xcode Command Line Tools

Xcode를 설치해야 gcc 등의 개발 도구를 사용할 수 있다. Xcode 전체를 설치할 필요가 없다면 Xcode Command Line Tools만 따로 설치할 수도 있다.

```
> xcode-select --install
```

참고로 Mac 에서는 gcc가 아니라 llvm을 사용한다. `gcc` 명령을 실행하면 실제로는 llvm의 C언어 front-end인 `clang` 명령이 실행된다.

## Install Homebrew

- web site : [https://brew.sh](https://brew.sh)
- GitHub : [https://github.com/Homebrew/brew/](https://github.com/Homebrew/brew/)

Homebrew는 Mac에서 패키지 설치와 관리를 쉽게 해주는 도구이다. 다양한 개발 도구들을 쉽게 구성할 수 있다.

- 다양한 프로그램 패키지들을 자동으로 매우 쉽게 설치/삭제/업그레이드 할 수 있다.
- 자동으로 의존성 관리를 해준다.
- 버전 별로 설치하여 사용할 수 있다.
- 패키지와 관련된 파일들을 특정한 위치 (default prefix : `/usr/local/Cellar`) 아래에 모두 설치하여 관리가 쉽고 설정이 꼬이는 경우가 적다.
- 필요한 경우 formula(Homebrew 에서 하나의 패키지를 나타내는 단위)를 직접 작성하여 추가할 수 있다.
- Git 과 Ruby 만 설치되어 있으면 동작한다.

Homebrew 설치 :

```
> /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" 
> brew help
> brew cask
```

Homebrew update and cleanup :

```
> brew update && brew upgrade brew-cask && brew cleanup && brew cask cleanup
```

## Install packages

Install basic modules :

```
$ brew install git vim python3 fzf wget httpie node
$ brew cask install spectacle iina iterm2 google-chrome visual-studio-code
$ brew cask install docker slack postman termhere freemind appcleaner coconutbattery
```

Install java-related modules :
```
$ brew cask install java homebrew/cask-versions/java8 jenv
$ brew install maven gradle plantuml
$ brew cask install intellij-idea-ce
$ brew install scala@2.11 apache-spark
```

sshpass 설치 ([[SSH enter password automatically using sshpass]] 참고) :

```
$ brew install https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb
```

## Spectacle Mac OS Window Manager settings

- web site : https://www.spectacleapp.com
- Github : https://github.com/eczarny/spectacle

My Key settings:

- `Control + Option + Command + Enter` : Fullscreen
- `Control + Option + Command + c` : Center
- `Control + Option + Command + h` : Left Half
- `Control + Option + Command + j` : Top Half
- `Control + Option + Command + k` : Bottom Half
- `Control + Option + Command + l` : Right Half
- `Control + Option + Command + u` : Upper Left
- `Control + Option + Command + i` : Upper Right
- `Control + Option + Command + m` : Lower Left
- `Control + Option + Command + ,` : Lower Right
- `Control + Option + Command + Right Arrow` : Next Display
- `Control + Option + Command + Left Arrow` : Previous Display
- Disable others

## Make python3 as default instead system pre-installed python2

Homebrew Formula info for python package :

```
youngho$ brew info python
python: stable 3.7.0 (bottled), HEAD
Interpreted, interactive, object-oriented programming language
https://www.python.org/
/usr/local/Cellar/python/3.7.0 (4,804 files, 102.4MB) *
  Poured from bottle on 2018-08-01 at 20:06:14
From: https://github.com/Homebrew/homebrew-core/blob/master/Formula/python.rb
==> Dependencies
Build: pkg-config ✘, sphinx-doc ✘
Required: gdbm ✔, openssl ✔, readline ✔, sqlite ✔, xz ✔
Optional: tcl-tk ✘
==> Options
--with-tcl-tk
	Use Homebrew's Tk instead of macOS Tk (has optional Cocoa and threads support)
--HEAD
	Install HEAD version
==> Caveats
Python has been installed as
  /usr/local/bin/python3

Unversioned symlinks `python`, `python-config`, `pip` etc. pointing to
`python3`, `python3-config`, `pip3` etc., respectively, have been installed into
  /usr/local/opt/python/libexec/bin

If you need Homebrew's Python 2.7 run
  brew install python@2

Pip, setuptools, and wheel have been installed. To update them run
  pip3 install --upgrade pip setuptools wheel

You can install Python packages with
  pip3 install <package>
They will install into the site-package directory
  /usr/local/lib/python3.7/site-packages

See: https://docs.brew.sh/Homebrew-and-Python
```

Add belows to `~/.bash_profile` file :

```
PYTHON_BIN_DIR_PATH=/usr/local/opt/python/libexec/bin
export PATH=${PYTHON_BIN_DIR_PATH}:${PATH}
```

## Java Settings

Find Java Home directory :

```
$ /System/Library/Frameworks/JavaVM.framework/Versions/Current/Commands/java_home
/Library/Java/JavaVirtualMachines/jdk1.8.0_181.jdk/Contents/Home
```

Add belows to `.bash_profile` file :

```
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_181.jdk/Contents/Home
export PATH=${JAVA_HOME}/bin:${PATH}:${SCALA_HOME}/bin
```

## jenv Settings

- web site : https://www.jenv.be/

Add below to `~/.bash_profile` file to initialize `jenv` :

```bash
if which jenv > /dev/null; then eval "$(jenv init -)"; fi
```

Run belows to add java versions to jenv :

```
$ jenv add /Library/Java/JavaVirtualMachines/jdk1.8.0_181.jdk/Contents/Home/
oracle64-1.8.0.181 added
1.8.0.181 added
1.8 added
$ jenv add /Library/Java/JavaVirtualMachines/jdk-10.0.2.jdk/Contents/Home/
oracle64-10.0.2 added
10.0.2 added
10.0 added
$ jenv versions
* system (set by /Users/youngho/.jenv/version)
  1.8
  1.8.0.181
  10.0
  10.0.2
  oracle64-1.8.0.181
  oracle64-10.0.2
$ jenv global oracle64-1.8.0.181
```

## 맥북 터치바 모델일 경우

- `System Preferences` - `Keyboard` > `Shortcuts` > `Function Keys` > `iTerm.app`, `Visual Studio Code.app`, `IntelliJ IDEA CE.app` 등 추가