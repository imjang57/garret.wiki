# HTTPie: Command-Line HTTP Client

Overview :

- install : `pip install httpie`
- usage : `http [flags] [METHOD] URL [ITEM [ITEM...]]`
- help : `http --help`
- web page: https://httpie.org
- github: https://github.com/jakubroztocil/httpie

# Examples

- Request 와 Response 모두 상세하게 출력: `http -v httpie.org`, `http --verbose httpie.org`
- HTTP 301, 302 Status code 가 Response 로 올 경우 해당 link 로 이동: `http --follow http://www.somesite.org`
- 최대 redirect 횟수를 지정(default: 30): `http --max-redirects 5 --follow http://www.somesite.org`
- header 만 출력: `http --headers httpie.org`, `http -h httpie.org`
- body 만 출력: `http --body httpie.org`, `http -b httpie.org`
- download: `http --download www.somesite.org/file`
- SSL CA Certificate: `http --verify=/path/to/ssl/certificate https://www.somesite.org`
- SSL Certificates verification disable: `http --verify=no https://www.somesite.org`
- SSL Version: `http --ssl=ssl3 https://www.somesite.org`

# POST request

POST request using  form:

```bash
$ http --from POST www.somesite.org name='myname' email='mymail@email.com'
```

POST request using json:

```bash
$ http POST www.somesite.org name=myname email=myname@email.com
```

HTTP Request:

```
PUT / HTTP/1.1
Accept: application/json, */*
Accept-Encoding: gzip, deflate
Content-Type: application/json
Host: example.org

{
    "name": "John",
    "email": "john@example.org"
}
```

Non-string JSON fields:

```bash
$ http POST www.somesite.org \
    name=myname email=myname@email.com \
    age:=30 married:=true \
    hobbies:='["football", "swimming"]' \ # Raw JSON
    description=@about-me.txt \ # Embed text file
    family=@family.json # Embed JSON file
```

# Custom header

```
$ http www.somesite.org User-Agent:Bacon/1.0 'Cookie:valued-visitor=yes;foo=bar' Accept:application/json Referer:http://httpie.org/
```

# HTTP Authentication

Basic Auth:

```bash
$ http --auth username:password 'www.somesite.org'
```

or

```bash
$ http -a username:password 'www.somesite.org'
```

Pass authentication info via prompt:

```bash
$ http -a username 'www.somesite.org'
```

Digest Auth:

```bash
$ http --auth-type=digest -a username:password www.somesite.org
```

# Session

create session

```bash
$ http --session=mysession -a myid:mypasswd www.somesite.com
```

use created session

```bash
$ http --session=mysession www.somesite.com
```
