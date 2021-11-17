Welcome to the KOSMOfinal-4- wiki!

이클립스 세팅 목록

# -JDK-
1. [Windows]-[Preferences]-[java]-[installed JREs] 에서 jdk1.8.0_291 (default) 가 install 되어있는지 확인




# -Server-

2.[Windows]-[Preferences]-[Server]-[Runtime Environments] 에서 [Add] 클릭후 Apache Tomcat v8.5 선택후 [Next] 톰캣이 설치된 경로를 선택해 준후 Finish
글 작성자의 경로 C:\Program Files\Apache Software Foundation\Tomcat 8.5 

  Server를 생성한 뒤
             Tomcat v8.5 Server at localhost-config 폴더에서 Context.xml 에 

              <WatchedResource>WEB-INF/web.xml</WatchedResource>
              <WatchedResource>${catalina.base}/conf/web.xml</WatchedResource>
              <Resource 	auth="Container" 				 
			        maxActive="100" 
			        maxIdle="30" 
			        maxWait="10000"  
			        type="javax.sql.DataSource" 
			        name="jdbc/Oracle11g_orclKOSMO00"
			        driverClassName="oracle.jdbc.driver.OracleDriver"
			        url="jdbc:oracle:thin:@127.0.0.1:1521:orclKOSMO00"
			        username="scott" 
			        password="tiger" />

  를 기입한다. (username 과 password 는 향후 DBA 의 의견에 따라 변경 될 수 있음)
  



# -Encoding-


3.[Windows]-[Preferences]-[General]-[Content Types] java Class File 선택후 하단 Default encoding 의 input area에 utf-8 작성후 Update 클릭 

                                           Text 선택후 하단 Default encoding 의 input area에 utf-8 작성후 Update 클릭 

4.[Windows]-[Preferences]-[General]-[Workspace] 에서 중하단 에 위치한 Text file encoding 을 other 선택후 UTF-8로 변경

5.[Windows]-[Preferences]-[Web] CSS File 선택후 Encoding 을  ISO 10646/Unicode(UTF-8) 로 변경

                                HTML File 선택후 Encoding 을  ISO 10646/Unicode(UTF-8) 로 변경

                                JSP File 선택후 Encoding 을  ISO 10646/Unicode(UTF-8) 로 변경




# -STS-


6.[HELP] - [Eclipse Marketplace] 에서 Find input area에 sts 를 검색  Spring Tools 3 (Standalone Edition) 3.9.14 RELEASE 를 Installed 한다.




# -lib-

7.Eclipes에서 github 와 연동 을 한뒤  git hub통해 project 를 import 하고 Hoppies 프로젝트를 우클릭 [Build Path] 를 선택  Libraries Tab 을 선택한 후

                                                                                                우측 [Add External JArs] 를 선택
                                                                                                 \git\KOSMOfinal-4-\Hoppies\WebContent\WEB-INF\lib 
                                                                                                 해당 경로에 있는 모든 lib를 추가해준다.










