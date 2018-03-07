# MacOS Finder 에서 숨김 파일(Hidden file) 보는 방법

Finder가 실행 중일 때 `Command + Shift + .` 을 누르면 숨김파일들이 회색으로 보인다. 다시 누르면 숨겨진다.

기본 설정을 숨김파일이 보이도록 바꾸려면 아래 명령을 실행한다.

```
$ defaults write com.apple.finder AppleShowAllFiles -bool true
```

또는

```
$ defaults write com.apple.finder AppleShowAllFiles YES
```

그리고 Finder 를 재시작하기 위해 아래 명령을 실행한다.

```
$ killall Finder
```

반대로 숨김파일들을 보이지 않게 하려면 아래와 같이 실행한다.

```
$ defaults write com.apple.finder AppleShowAllFiles -bool false
```

또는

```
$ defaults write com.apple.finder AppleShowAllFiles NO
```

그리고 Finder 를 재시작하기 위해 아래 명령을 실행한다.

```
$ killall Finder
```