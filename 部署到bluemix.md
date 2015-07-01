1. 本地安装CF command line tool:<br/>
https://github.com/cloudfoundry/cli/releases<br/>
<br/>
用eclipse把项目导出为mysurvey.war文件，放到本地目录下，比如：<br/>
C:\10_myproject\suvery_deploy\mysurvey.war
<br/>
可以在bluemix上申请一个account用于部署测试（或者用我的account：  lichlei@cn.ibm.com，有需要密码的直接ping我）<br/>
https://console.ng.bluemix.net/
<br/>
在命令行下，依次输入如下命令，完成部署<br/>
cf api https://api.eu-gb.bluemix.net<br/>
cf login -u lichlei@cn.ibm.com -o lichlei@cn.ibm.com -s dev<br/>
cf push mysurveyDW -p C:\10_myproject\suvery_deploy\mysurvey.war<br/>
cf logs mysurveyDW --recent<br/>

然后到如下地址测试：<br/>
mysurvey website:
http://mysurveydw.eu-gb.mybluemix.net/login

注意：
我发现bluemix无法解析spring配置文件中的 profile属性：
<beans profile="staging">
所以在部署之前，需要check一下applicationContext.xml文件，把<beans profile="staging">注释掉， 只保留staging的配置内容：
	**<!-- beans profile="staging"-->**
		<bean id="configProperties"
			class="org.springframework.beans.factory.config.PropertiesFactoryBean">
			<property name="ignoreResourceNotFound" value="true" />
			<property name="locations">
				<list>
					<value>classpath*:/application.properties</value>
					<value>classpath*:/application.staging.properties</value>
				</list>
			</property>
		</bean>

		<context:property-placeholder
			ignore-resource-not-found="true" properties-ref="configProperties" />

		<bean id="dataSource"
			class="org.springframework.jdbc.datasource.SimpleDriverDataSource">
			<property name="driverClass" value="${jdbc.driver}" />
			<property name="url" value="${jdbc.url}" />
			<property name="username" value="${jdbc.username}" />
			<property name="password" value="${jdbc.password}" />
		</bean>
**	<!-- /beans-->**