phoneBean.java
package Javabean;

import java.io.UnsupportedEncodingException;

public class phoneBean {
	String phoneName,color;
	int price;

	
	public String getPhoneName() {
		return phoneName;
	}

	
	public void setPhoneName(String phoneName) {
    byte b[]=null;
	try {
		b = phoneName.getBytes("ISO-8859-1");
	} catch (UnsupportedEncodingException e) {
		// TODO Auto-generated catch block
		e.printStackTrace();
	}
    
    phoneName=new String(b);
		
		
		this.phoneName = phoneName;
	}

	
	public String getColor() {
		return color;
	}

	
	public void setColor(String color) {
		byte b[]=null;
		try {
			b = color.getBytes("ISO-8859-1");
		} catch (UnsupportedEncodingException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		color=new String(b);
		this.color = color;
	}
	public int getPrice() {
		return price;
	}


	
	public void setPrice(int price) {
		this.price = price;
	}
}

	
	
Input.jsp
<%@ page language="java" import="java.util.*" pageEncoding="gb2312"%>
<%@ page import="Javabean.phoneBean" %>
</head>
  
  <body bgcolor="pink">
  <jsp:useBean id="phone" class="Javabean.phoneBean" scope="session"/>
  <form action="show.jsp" method="post"><br>
    手机品牌：<input type="text" name="phoneName"><br>
      颜色：<input type="text" name="color"><br>
        价格：<input type="text" name="price">
        <input type="submit" value="提交">
  </form>
  
  </body>
Show.jsp
<%@ page language="java" import="java.util.*" pageEncoding="gb2312"%>
<%@ page import="Javabean.phoneBean" %>

<body bgcolor="green">
    <jsp:useBean id="phone" class="Javabean.phoneBean" scope="session"/><table border=2 bgcolor=pink>
    <jsp:setProperty property="*" name="phone"/>
    <tr><td>手机品牌</td><td>颜色</td><td>价格</td></tr>
    <tr><td><jsp:getProperty property="phoneName" name="phone"/></td>
    <td><jsp:getProperty property="color" name="phone"/></td>
    <td><jsp:getProperty property="price" name="phone"/></td></tr></table>
  </body>

