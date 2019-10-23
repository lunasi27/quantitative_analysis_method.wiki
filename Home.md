# 任务安排：
* __实现自动化选股功能__
  1. ~~创建一个新的branch（dev）用于开发继承当前的master branch。将剥离了交易代码的源码重新定义为master branch。~~
  2. ~~开发web服务器用来展示当天选出股票。~~
      * ~~使用docker 容器化部署（将数据库和web server打包到一起）。~~
      * ~~在部署服务器上安装python环境（rqalpha, ...），mongo数据库~~
  3. 数据库和web server部署在一个容器中，会导致web升级时数据库服务不可用，因此需要将web server和数据库服务器分成两个容器。
      * 将容器分开后web server与数据库之间使用docker的link参数连接
      * 在web server的启动前自动pull最新代码，这样在每次更新web之后，就不用重新build 容器了
      * 从产品发布角度看，很少有企业将git直接打包在docker image中。而是选择在本地codefreeze了以后构建docker image
  4. 因为云端服务器的内存问题，选股计算部分不能直接在云端进行。因此，我采用本地计算，然后结果上传云端的方式作为折中。
      * 因此我需要在本地定时计算当天的选股结果
      * 日后可以考虑，创建一个crontab/jenkins服务，用于定时更新当天的交易数据和执行选股操作
* __web server前端优化__
  1. 前端框架选型调研（倾向于Vue）
  2. 是否需要login模块
  3. CSS样式学习
  4. 添加导航栏
  4. 

