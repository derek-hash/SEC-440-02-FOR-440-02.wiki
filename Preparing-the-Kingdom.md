Invoke-WebRequest : The request was aborted: Could not create SSL/TLS secure channel. 

To fix this simply do this command before trying to invoke a web request: 
<br>
**[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12**



[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

mkdir C:\Tools\Sysmon

cd C:\Tools\Sysmon

Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"

Expand-Archive -Path "Sysmon.zip" -DestinationPath "."

Invoke-WebRequest -Uri "https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml" -OutFile "sysmonconfig.xml"