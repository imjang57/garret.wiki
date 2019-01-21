get system datetime :

```
> date
Thu Nov  1 15:38:43 KST 2018
```

get formatted system datetime :

```
> date "+%Y%m%d %H:%M:%S.%s"
20181101 15:39:12.1541054352
```

get 1 day ago datetime:

```
> date --date "-1 day" "+%Y%m%d %H:%M:%S.%s"
20181031 15:39:12.1541054352
```

get 2 day ago datetime:

```
> date --date "-1 day" "+%Y%m%d %H:%M:%S.%s"
20181030 15:39:12.1541054352
```

날짜와 시간 사이는 무조건 공백으로 구분해줘야 제대로 동작 :

```
$ date --date "2019010914" "+%Y-%m-%d %H"
201901-09-14 00
```
