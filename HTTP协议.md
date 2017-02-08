HTTP请求消息实例：<br>
GET /hello.htm HTTP/1.1 <br>
Accept: */*    <br>
Accept-Language: zh-cn <br>
Accept-Encoding: gzip, deflate <br>
If-Modified-Since: Wed, 17 Oct 2007 02:15:55 GMT <br>
If-None-Match: W/"158-1192587355000" <br>
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1) <br>
Host: 192.168.2.162:8080 <br>
Connection: Keep-Alive <br>

HTTP响应消息实例 <br>
HTTP/1.1 200 OK                                              //请求成功  <br>
Server: Microsoft-IIS/5.0                                    //web服务器  <br>
Date: Thu,08 Mar 200707:17:51 GMT <br>
Connection: Keep-Alive   <br>                              
Content-Length: 23330 <br>
Content-Type: text/html <br>
Expries: Thu,08 Mar 2007 07:16:51 GMT <br>
Set-Cookie: ASPSESSIONIDQAQBQQQB=BEJCDGKADEDJKLKKAJEOIMMH; path=/   <br>
Cache-control: private <br>