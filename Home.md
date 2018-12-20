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

How To create exe with pyinstaller

* add python the enviroment
* abcdef
```   C:\Python27;C:\Python27\Scripts;```
. Install pip
   ```cd C:\Python27\Scripts>```
   easy_install.exe pip
2, Install pyserial
   pip install pyserial
3, Install enum
   pip install enum
4, Install pyinstaller
   python -m pip install pyinstaller
5, build exe for project
   cd Pairing_Test_0v2
   pyinstaller pucks_pairing.py --hidden-import pyserial  --hidden-import enum
   yes
6, exe file was created in Pairing_Test_0v2\dist\pucks_pairing```