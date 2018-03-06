# SSH enter password automatically using sshpass

개발 장비에 수시로 접근할 때 SSH 로그인을 쉽게하기 위해서 Key 를 등록해서 사용하면 편하다. 하지만 Key 관리도 귀찮고 개발 장비마다 Key 를 넣는 것도 귀찮다. 이럴 때 간단하게 `sshpass` 를 이용하면 비밀번호를 자동으로 입력하여 로그인할 수 있다.

```bash
$ sshpass -p<My Password> ssh -p <SSH Port> youngho@192.168.0.5
```

## Install sshpass using brew

`brew search sshpass` 를 실행하면 다음과 같이 출력된다.

```bash
$ brew search sshpass
==> Searching local taps...
==> Searching taps on GitHub...
==> Searching blacklisted, migrated and deleted formulae...
We won't add sshpass because it makes it too easy for novice SSH users to
ruin SSH's security.
```

SSH 보안을 깨기 쉬우니까 brew 에서는 sshpass 지원을 추가할 생각이 없다는 뜻이다.

대신 비공식 brew 패키지로 설치할 수 있다.

Install from unofficial brew package :

```bash
$ brew install https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb
```

위에서 사용된 brew package 내용을 보니 다음과 같다.

```ruby
require 'formula'

class Sshpass < Formula
  url 'http://sourceforge.net/projects/sshpass/files/sshpass/1.06/sshpass-1.06.tar.gz'
  homepage 'http://sourceforge.net/projects/sshpass'
  sha256 'c6324fcee608b99a58f9870157dfa754837f8c48be3df0f5e2f3accf145dee60'

  def install
    system "./configure", "--disable-debug", "--disable-dependency-tracking",
                          "--prefix=#{prefix}"
    system "make install"
  end

  def test
    system "sshpass"
  end
end
```
