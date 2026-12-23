[StudentServlet.java](https://github.com/user-attachments/files/36771782/StudentServlet.java)# Servlet-Assignment
[employeeServlet.java](https://github.com/user-attachments/files/36769967/employeeServlet.java)
package com.employee.project;

import java.io.IOException;
import java.io.PrintWriter;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

@WebServlet("/EmployeeServlet")
public class employeeServlet extends HttpServlet {

    protected void doPost(HttpServletRequest request,
            HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        int id = Integer.parseInt(request.getParameter("emp_id"));
        String name = request.getParameter("emp_name");
        String email = request.getParameter("email");
        String department = request.getParameter("department");
        double salary = Double.parseDouble(
                request.getParameter("salary"));

        String url = "jdbc:mysql://localhost:3306/employee_db";
        String username = "root";
        String password = "Aruna@_13";

        try {

            // Load MySQL Driver
            Class.forName("com.mysql.cj.jdbc.Driver");

            // Create Connection
            Connection con = DriverManager.getConnection(
                    url, username, password);

            // Insert Query
            String sql = "INSERT INTO employee VALUES (?, ?, ?, ?, ?)";

            PreparedStatement ps = con.prepareStatement(sql);

            ps.setInt(1, id);
            ps.setString(2, name);
            ps.setString(3, email);
            ps.setString(4, department);
            ps.setDouble(5, salary);

            // Execute Query
            int result = ps.executeUpdate();

            if (result > 0) {
                out.println("<h2>Employee Registered Successfully!</h2>");
            } else {
                out.println("<h2>Employee Registration Failed!</h2>");
            }

            ps.close();
            con.close();

        } catch (Exception e) {

            out.println("<h2>Error: " + e.getMessage() + "</h2>");

        }



        [Uploading StudentServlet.java…]()
        
package com.example;

import java.io.IOException;
import java.io.PrintWriter;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

@WebServlet("/StudentServlet")
public class StudentServlet extends HttpServlet {

    String url = "jdbc:mysql://localhost:3306/student_db";
    String username = "root";
    String password = "Aruna@_13";

    protected void doPost(HttpServletRequest request,
            HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();

        String action = request.getParameter("action");

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");

            Connection con = DriverManager.getConnection(
                    url, username, password);

            if ("search".equals(action)) {

                int id = Integer.parseInt(
                        request.getParameter("student_id"));

                String sql = "SELECT * FROM student WHERE student_id=?";

                PreparedStatement ps = con.prepareStatement(sql);
                ps.setInt(1, id);

                ResultSet rs = ps.executeQuery();

                if (rs.next()) {

                    String name = rs.getString("student_name");
                    String email = rs.getString("email");
                    String course = rs.getString("course");

                    out.println("<h2>Student Details</h2>");

                    out.println("<form action='StudentServlet' method='post'>");

                    out.println("<input type='hidden' name='student_id' value='" + id + "'>");

                    out.println("Student ID: " + id + "<br><br>");

                    out.println("Name: <input type='text' name='student_name' value='" + escape(name) + "' required><br><br>");

                    out.println("Email: <input type='email' name='email' value='" + escape(email) + "' required><br><br>");

                    out.println("Course: <input type='text' name='course' value='" + escape(course) + "' required><br><br>");

                    out.println("<button type='submit' name='action' value='update'>Update</button>");

                    out.println("<button type='submit' name='action' value='delete'>Delete</button>");

                    out.println("</form>");

                } else {
                    out.println("<h2>Student Not Found!</h2>");
                }

                rs.close();
                ps.close();

            } else if ("update".equals(action)) {

                int id = Integer.parseInt(
                        request.getParameter("student_id"));

                String name = request.getParameter("student_name");
                String email = request.getParameter("email");
                String course = request.getParameter("course");

                String sql = "UPDATE student SET student_name=?, email=?, course=? WHERE student_id=?";

                PreparedStatement ps = con.prepareStatement(sql);

                ps.setString(1, name);
                ps.setString(2, email);
                ps.setString(3, course);
                ps.setInt(4, id);

                int result = ps.executeUpdate();

                if (result > 0) {
                    out.println("<h2>Student Updated Successfully!</h2>");
                } else {
                    out.println("<h2>Student Update Failed!</h2>");
                }

                ps.close();

            } else if ("delete".equals(action)) {

                int id = Integer.parseInt(
                        request.getParameter("student_id"));

                String sql = "DELETE FROM student WHERE student_id=?";

                PreparedStatement ps = con.prepareStatement(sql);
                ps.setInt(1, id);

                int result = ps.executeUpdate();

                if (result > 0) {
                    out.println("<h2>Student Deleted Successfully!</h2>");
                } else {
                    out.println("<h2>Student Delete Failed!</h2>");
                }

                ps.close();

            } else {
                out.println("<h2>Invalid Action!</h2>");
            }

            con.close();

        } catch (Exception e) {

            out.println("<h2>Error: " + escape(e.getMessage()) + "</h2>");
            e.printStackTrace();
        }

        out.println("<br><a href='student.html'>Back to Student Search</a>");
    }

    private String escape(String value) {

        if (value == null) {
            return "";
        }

        return value.replace("&", "&amp;")
                    .replace("<", "&lt;")
                    .replace(">", "&gt;")
                    .replace("\"", "&quot;")
                    .replace("'", "&#39;");
    }
}


    }
}
