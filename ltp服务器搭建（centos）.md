
1.安装cmake 
Cmake下载https://cmake.org/download/
解压后进入文件根目录，依次运行命令：
./bootstrap
 Make&&make install
2.安装ltp
  HTTPS://WWW.LTP-CLOUD.COM/ 
  下载两个文件：ltp-3.3.1.tar.gz和ltp-data-v3.3.1.zip
  准备工作：将项目文件解压，数据模型是放在主文件夹中，将模型文件解压到项目文件中。
  例如：/mnt/ltp-3.3.1/ltp-data-v3.3.1/
  进入ltp-3.3.1/
  ./configure
   Make
  vi /src/ltp/*.cpp
  第155行修改ltp运行目录（否则会报错）
  ./configure 
  Make&&make install
3.启动ltp 
  ll /opt/ltp/bin/
    出现ltp_test和ltp_server

    运行命令：./bin/ltp_server –port 6666&