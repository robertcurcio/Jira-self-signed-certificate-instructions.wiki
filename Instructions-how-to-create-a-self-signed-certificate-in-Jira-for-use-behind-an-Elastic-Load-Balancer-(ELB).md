Enable SSL on the ELB and attach the SSM certificate in the listener config. Listener should be configured for 443 inbound to 8443; which is the front end of Jira.


Create the RSA keys and keystore 
 
`keytool -genkey -alias jira -keyalg RSA -keystore /var/atlassian/application-data/jira/jira.jks`

Change permissions and ownership of the keystore 
Verify Keystore Alias and password.
1. Password should be jiradb and alias named jira (You will need this for the server.xml) 
`keytool -list -keystore /var/atlassian/application-data/jira/jira.jks`

Edit the server.xml like this: 
1.	Make sure to uncomment out line before and after the =====

`vi /opt/atlassian/jira/conf/server.xml`
 
```====================================================================================
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
maxHttpHeaderSize="8192" SSLEnabled="true"
maxThreads="150" minSpareThreads="25"
enableLookups="false" disableUploadTimeout="true"
acceptCount="100" scheme="https" secure="true"
sslEnabledProtocols="TLSv1,TLSv1.1"
clientAuth="false" sslProtocol="TLSv1.1" useBodyEncodingForURI="true"
keyAlias="jira" keystoreFile="/var/atlassian/application-data/jira/jira.jks" keystorePass="jiradb
```
Edit the web.xml 

`vi /opt/atlassian/jira/atlassian-jira/WEB-INF/web.xml`

1. Add this to the second to last line:

```
<security-constraint>
        <web-resource-collection>
                <web-resource-name>all-except-attachments</web-resource-name>
                <url-pattern>*.jsp</url-pattern>
                <url-pattern>*.jspa</url-pattern>
                <url-pattern>/browse/*</url-pattern>
                <url-pattern>/issues/*</url-pattern>
        </web-resource-collection>
        <user-data-constraint>
                <transport-guarantee>CONFIDENTIAL</transport-guarantee>
        </user-data-constraint>
</security-constraint>
```
Then restart the Jira service.
