FirstBean.java


package com.beans;

public class FirstBean {
	
	public String username="WEB";
	public String password="123456";
	//在source中可以找到Generate Delegate Methods中找到public String的自动生成代码。
	
	public String getUsername() {
		return username;
	}
	
	public void setUsername(String username) {
		this.username = username;
	}
	
	public String getPassword() {
		return password;
	}
	
	

	public void setPassword(String password) {
		this.password = password;
	}
	
	
}
bean1test.jsp


<%@ page language="java" import="java.util.*" pageEncoding="gb2312"%>
<%@ page import="com.beans.FirstBean" %>
<body>
  <%--page 是服务器创建的内置对象，跟request,session一样 --%>
   <jsp:useBean id="testbean" class="com.beans.FirstBean"  scope="application"/><%--先用scope判断访问页面，如果id 中存在testean则直接执行，若没有则使用class命令调用java
   片段，当scope="page 是以上执行之后第二次只能在当前页面才能执行，如果是"request" 则只有当两个页面共同做出反应时才可以在一个页面进行一次执行后第二次在另一个页面才可以进行，若是session时能在当前所有页面进行
   若是application时，所有用户共同使用 --%>

<%
testbean.setUsername("javabeantest");
testbean.setPassword("000000000");
%><h1><%=testbean.getUsername() %></h1>
<%=testbean.getPassword() %></h1>
<jsp:forward page="bean2.jsp"/>
<a href="bean2.jsp">请求超链接到bean2.jsp页面</a>
  </body>

bean2.jsp

<%@ page language="java" import="java.util.*" pageEncoding="gb2312"%>
<%@ page import="com.beans.FirstBean" %>
 <body>
  <%--page 是服务器创建的内置对象，跟request,session一样 --%>
   <jsp:useBean id="testbean" class="com.beans.FirstBean"  scope="application"/><%--先用scope判断访问页面，如果id 中存在testean则直接执行，若没有则使用class命令调用java
   片段，当scope="page 是以上执行之后第二次只能在当前页面才能执行，如果是"request" 则只有当两个页面共同做出反应时才可以在一个页面进行一次执行后第二次在另一个页面才可以进行，若是session时能在当前所有页面进行
   若是application时，所有用户共同使用 --%>
<h1><%=testbean.getUsername() %></h1>
<h1><%=testbean.getPassword() %></h1>


  </body>

bean3.jsp

<%@ page language="java" import="java.util.*" pageEncoding="gb2312"%>
<%@ page import="com.beans.FirstBean" %>
 <body bgcolor=red>
  <%--page 是服务器创建的内置对象，跟request,session一样 --%>
   <jsp:useBean id="testbean" class="com.beans.FirstBean"  scope="application"/> <%--先用scope判断访问页面，如果id 中存在testean则直接执行，若没有则使用class命令调用java
   片段，当scope="page 是以上执行之后第二次只能在当前页面才能执行，如果是"request" 则只有当两个页面共同做出反应时才可以在一个页面进行一次执行后第二次在另一个页面才可以进行，若是session时能在当前所有页面进行
   若是application时，所有用户共同使用 --%>
<h1><%=testbean.getUsername() %></h1>
<h1><%=testbean.getPassword() %></h1>


  </body>



