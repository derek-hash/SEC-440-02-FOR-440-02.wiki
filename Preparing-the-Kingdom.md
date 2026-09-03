Invoke-WebRequest : The request was aborted: Could not create SSL/TLS secure channel. 

To fix this simply do this command before trying to invoke a web request: 
<br>
**[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12**