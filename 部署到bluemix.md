1. 本地安装CF command line tool:
https://github.com/cloudfoundry/cli/releases

用eclipse把项目导出为mysurvey.war文件，放到本地目录下，比如：
C:\10_myproject\suvery_deploy\mysurvey.war

可以在bluemix上申请一个account用于部署测试（或者用我的account：  lichlei@cn.ibm.com，有需要密码的直接ping我）
https://console.ng.bluemix.net/
在命令行下，依次输入如下命令，完成部署
cf api https://api.eu-gb.bluemix.net
cf login -u lichlei@cn.ibm.com -o lichlei@cn.ibm.com -s dev
cf push mysurveyDW -p C:\10_myproject\suvery_deploy\mysurvey.war
cf logs mysurveyDW --recent

然后到如下地址测试：
mysurvey website:
http://mysurveydw.eu-gb.mybluemix.net/login