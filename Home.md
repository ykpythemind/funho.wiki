### 永続化 ↓ 

```
$ cat /etc/supervisor/conf.d/test.conf
[program:funho]
command=/home/ubuntu/go/src/github.com/ykpythemind/funho/funho
stdout_logfile=/var/log/funho.log
redirect_stderr=true
directory=/home/ubuntu/go/src/github.com/ykpythemind/funho
environment=CONFIGOR_ENV="production"
```


```
$ sudo supervisorctl reload
$ sudo supervisorctl status funho
$ sudo supervisorctl restart funho
```
