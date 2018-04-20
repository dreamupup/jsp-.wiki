realmain.java

package Javabean;

public class realmain {
	double a,b,h,eare;

	
	public double getA() {
		return a;
	}

	
	public void setA(double a) {
		this.a = a;
	}

	
	public double getB() {
		return b;
	}

	
	public void setB(double b) {
		this.b = b;
	}

	
	public double getH() {
		return h;
	}

	public void setH(double h) {
		this.h = h;
	}

	public double getEare() {
		eare=(a+b)*h/2;
		return eare;
	}
	

}
Input1.jsp
<%@ page language="java" import="java.util.*" pageEncoding="gb2312"%>
<%@ page import="Javabean.realmain" %>
<body bgcolor=pink>
    <jsp:useBean id="tixing" class="Javabean.realmain" scope="session"/>
    <form>
        梯形上底  <input type="text" name="a"/><br>
        梯形下底  <input type="text" name="b"/><br>
        梯形高  <input type="text" name="h"/><br>   
        <input type="submit" value="计算面积"> 
    </form>
    <jsp:setProperty property="*" name="tixing"/>
    当梯形的上底a,下底b,高h分别为  <jsp:getProperty property="a" name="tixing"/>
      , <jsp:getProperty property="b" name="tixing"/>
      , <jsp:getProperty property="h" name="tixing"/><br>
      梯形的面积= <jsp:getProperty property="eare" name="tixing"/><br>
  </body>
