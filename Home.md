# 任务安排：
* 实现自动化选股功能
  1. 创建一个新的branch（dev）用于开发继承当前的master branch。将剥离了交易代码的源码重新定义为master branch。
  2. 开发web服务器用来展示当天选出股票。
  3. 在部署服务器上安装python环境（rqalpha, ...），mongo数据库
  4. 在部署的目标机器上创建一个crontab/jenkins服务，用于定时更新当天的交易数据和执行选股操作。
  5. 在部署服务器上部署web服务器，展示当前选出的股票。
  6. 使用docker 容器化部署（将数据库和web server打包到一起）。

