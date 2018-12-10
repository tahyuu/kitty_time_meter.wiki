Welcome to the kitty_time_meter wiki!


### How to install sqlite in windows.
1. 您需要下载 sqlite-tools-win32-*.zip 和 sqlite-dll-win32-*.zip 压缩文件。 
```
https://www.sqlite.org/download.html
```
2. 创建文件夹 C:\sqlite，并在此文件夹下解压上面两个压缩文件，将得到 sqlite3.def、sqlite3.dll 和 sqlite3.exe 文件。
3. 添加 C:\sqlite 到 PATH 环境变量，最后在命令提示符下，使用 sqlite3 命令，将显示如下结果。
```
C:\>sqlite3
SQLite version 3.7.15.2 2013-01-09 11:53:05
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite>
```
### How to get task from xiaoheiban
```
# -*- coding: utf-8 -*-
import urllib
import urllib2
import cookielib
import random
import json
import time
from bs4 import BeautifulSoup

def bs4_paraser(html):
    all_value = []
    value = {}
    soup = BeautifulSoup(html, 'html.parser')
    all_div = soup.find_all('div', attrs={'class': 'message-other sign_message'})
    #print all_div
    for row in all_div:
        teacher=''
        msg=''
        all_div_teacher = row.find_all('div', attrs={'class': 'main'},limit=1)
        if all_div_teacher:
            teacher=all_div_teacher[0].h1.string
            if teacher==u'二（4）班(杨丽)':
                pass
                #print u'数学',
            elif teacher==u'二（4）班(陈红)':
                pass
                #print u'英语',
            elif teacher==u'二（4）班(唐佳媛)':
                pass
                #print u'语文',
            #print all_div_teacher[0].h1.string
       
        all_div_date = row.find_all('div', attrs={'class': 'bottom'},limit=1)
        if all_div_date:
            pass
            #print all_div_date[0].span.string,

        all_div_msg = row.find_all('div', attrs={'class': 'content'},limit=1)
        if all_div_msg:
            if all_div_msg[0].span:
                msg=all_div_msg[0].span.string
            elif all_div_msg[0].dd:
                msg=all_div_msg[0].dd.string
            if msg:
                print msg,
            
        print
def GetTask():
        filename = 'cookie.txt'
        cookie = cookielib.MozillaCookieJar(filename)
        opener = urllib2.build_opener(urllib2.HTTPCookieProcessor(cookie))
        #login
        loginUrl= 'https://www.xiaoheiban.cn//NewUser-login?username=18321631629&password=rain20110621&autologin=true'
        buff= opener.open(loginUrl)
        loginstatus= buff.read()
        if  eval(loginstatus)["status"]==200:
            msgUrl= 'https://www.xiaoheiban.cn/Message'
            buff= opener.open(msgUrl)
            msg = buff.read()
            bs4_paraser(msg)


if __name__=="__main__":
    GetTask()

```

### How to use regular expression

```
\d*[、]\S*?。
\d*[.]\S*



\d*[.|、]\S*[。]*

\d*[.|、]\S*?[。]+
[1-5]{1}[\、|\.][\u4e00-\u9fa5|\w|\d|\、|\：|\（\|）|\，|\《|\》|\-|\.|\—]+
```