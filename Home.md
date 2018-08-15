package pack;

import java.lang.*;
import java.io.*;
import java.sql.*;
import java.util.*;

import javax.servlet.*;
import javax.servlet.http.*;
public class Deletion extends HttpServlet
{    
       String employee_html;
       String employeeid;
       boolean flag=false;
       public void doPost(HttpServletRequest request, HttpServletResponse response)throws ServletException, IOException
       {
          try
           {
               response.setContentType("text/html;charset=UTF-8");
               PrintWriter out = response.getWriter();
               response.setContentType("text/html");  
               employee_html=request.getParameter("empID");
                
               Class.forName("org.gjt.mm.mysql.Driver").newInstance();
              Connection santhosh=DriverManager.getConnection("jdbc:mysql://localhost:3306/employees","root","mysql");
              Statement s=santhosh.createStatement();
              s.execute("select *from users");   
              ResultSet rs=s.getResultSet();   
              while(rs.next()) 
               {
            	  employeeid=rs.getString("empID");
                     
                    if(employee_html.equals(employeeid))          // another formate  if((un==dbn)&&(up==dbp)&&(uco==dbco))
                     {
                         s.executeUpdate("delete from users where empID='"+employee_html+"'");
                        flag=true;
                          break; 
                   } 
             }  
            if(flag==true)
                  out.println("<font color=green>"+employeeid+" is deleted successfully");
             else
               out.println("<font color=red>Sorry "+employee_html+" is Not Available");
            s.close();
            //c.close(); 
           out.close(); 
       } 
       catch(IOException e)
        { 
           System.out.println(e.getMessage());
        }
        catch(SQLException e)
        { 
           System.out.println(e.getMessage());
        } 
       catch(ClassNotFoundException e)
        { 
           System.out.println(e.getMessage());
        } catch (InstantiationException e) {
		// TODO Auto-generated catch block
		e.printStackTrace();
	} catch (IllegalAccessException e) {
		// TODO Auto-generated catch block
		e.printStackTrace();
	}
    }
}