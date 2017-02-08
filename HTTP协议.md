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


1、状态行格式如下：
HTTP-Version Status-Code Reason-Phrase CRLF
其中，HTTP-Version表示服务器HTTP协议的版本；Status-Code表示服务器发回的响应状态代码；Reason-Phrase表示状态代码的文本描述。
状态代码有三位数字组成，第一个数字定义了响应的类别，且有五种可能取值：
1xx：指示信息--表示请求已接收，继续处理
2xx：成功--表示请求已被成功接收、理解、接受
3xx：重定向--要完成请求必须进行更进一步的操作
4xx：客户端错误--请求有语法错误或请求无法实现
5xx：服务器端错误--服务器未能实现合法的请求
常见状态代码、状态描述、说明：
200 OK      //客户端请求成功
400 Bad Request  //客户端请求有语法错误，不能被服务器所理解
401 Unauthorized //请求未经授权，这个状态代码必须和WWW-Authenticate报头域一起使用 
403 Forbidden  //服务器收到请求，但是拒绝提供服务
404 Not Found  //请求资源不存在，eg：输入了错误的URL
500 Internal Server Error //服务器发生不可预期的错误
503 Server Unavailable  //服务器当前不能处理客户端的请求，一段时间后可能恢复正常
eg：HTTP/1.1 200 OK （CRLF）


HTTP的请求方法包括如下几种：

q      GET

q      POST

q      HEAD

q      PUT

q      DELETE

q      OPTIONS

q      TRACE

q      CONNECT