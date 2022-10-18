# **Welcome to the linkedmein  wiki!**

Here are the project of the course DSE105/03 Web Development Platform for the September 2022 semester that I made.
## Pre-requisites

This is the tools i used to implement this assignment
* Development IDE (Eclipse/Spring Tools)
* Frontend/backend tech pack (XAMPP)
* Spring 2.7.4
# 1. Generate project with Spring Initialzr
Choose the following dependencies:
* Spring Web
* Spring Boot Devtools
* Mysql Driver
* Spring Data JPA
# 2. Prepare project for Eclipse development environment
Unzip the project. Import as existing Maven project into Eclipse development environment.
# 3. Add persistance configuration on application.properties
Create your database accordingly. For example, the database schema here is demo. Since im using XAMPP, i will create a database scheme named demo through phpmyadmin page. Ensure that your username and password for database are correct.
```
spring.datasource.url=jdbc:mysql://localhost:3306/linkedmein
spring.datasource.username=root
spring.datasource.password=
spring.datasource.driver=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQLInnoDBDialect

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.format_sql=true

spring.mvc.view.prefix: /WEB-INF/jsp/
spring.mvc.view.suffix: .jsp
```
# 4. Create homepage
First of all, create a directory (webapp, WEB-INF, jsp) in main directory by following this project directory structure.
```
 src > main > webapp > WEB-INF > jsp
```
# 5. Add JSTL and Custom Tag Library
JSP pages work with JSTL tag library. Add the following lines after <!doctype html> but before opening of each of .jsp page

When you create a new html file
For Example :
```
<!doctype html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Sign up</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-gH2yIJqKdNHPEq0n4Mqa/HGKIhSkIHeL5AyhkYV8i59U5AR6csBvApHHNl/vI1Bx" crossorigin="anonymous">
  </head>
  <body>
    <form class="mb-4" action="/process_signup" method="post" modelattribute="user">
        <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
    <div class="card mt-5" style="width: 20rem; margin: auto;">
        <div class="card-body text-center">
            <form class="mb-4">
                <span class="navbar-brand mt-1 h1">Linked<span class="text-primary">Me</span>In</span>
                <h1 class="mb-4">Sign up</h1>
                <div class="form-group mt-2">
                    <label for="username" class="visually-hidden">username</label>
                    <input type="text" id="username" name="username" class="form-control" placeholder="Username" required autofocus>
                </div>
                <div class="form-group mt-2">
                    <label for="email" class="visually-hidden">email</label>
                    <input type="email" id="email" name="email" class="form-control" placeholder="Email" required>
                </div>
                <div class="form-group mt-2 mb-5">
                    <label for="password" class="visually-hidden">password</label>
                    <input type="password" id="password" name="password" class="form-control" placeholder="Password">
                </div>
                <div class="form-group d-grid gap-2">
                    <button class="btn btn-success w-100">Sign up with email</button>
                </div>
                <footer class="mt-5 text-muted">&copy; 2022. <a href="/">linkedMeIn</a> portal.<br/>
                    Made with <i class="fa-solid fa-heart"></i> in Penang.<br/>
                    <i class="fa-brands fa-github"></i>
                    <a href=""> linkedmein</a>
                </footer>
            </form>
        </div>
    </div>

    <script src="https://kit.fontawesome.com/e19fcdf015.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-A3rJD856KowSb7dwlZdYEkO39Gagi7vIsF0jrRAoQmDKKtQBHUuLZ9AsSv4jD4Xa" crossorigin="anonymous"></script>
  </body>
</html>
```
# 6. Configure Servlet Dispatcher on main program
Make sure your main program is prepared for SpringBootServletInitializer. Have a look into the code below and setup yours.

In /demo/src/main/java/com/example/demo/LolApplication.java add this code

Make sure the Name of the application is the same and remember to import
```
@SpringBootApplication
public class AbcApplication extends SpringBootServletInitializer {
	
	@Override
	protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
		return application.sources(AbcApplication.class);
	}

	public static void main(String[] args) {
		SpringApplication.run(AbcApplication.class, args);
	}
}
```
# 7. Create Controller package and a Controller Class for Routing setup
Create a new package in the application.java and add .controller to the name behind. Then add a new class call controller to the package.

Important Make sure the Return “homepage” is the same as your filename.
```
@Controller
public class controller {
	@Autowired
	private UserService userService;
	
	// get homepage
	@GetMapping("/")
	public String getHomePage() {
		return "homepage";
	}
```
# 8. Update Dependencies on pom.xml (Tomcat)
```
<dependency>
    		<groupId>org.apache.tomcat.embed</groupId>
    		<artifactId>tomcat-embed-jasper</artifactId>
    		<version>9.0.44</version>
		</dependency>
		<dependency>
    		<groupId>javax.servlet</groupId>
    		<artifactId>jstl</artifactId>
    		<version>1.2</version>
		</dependency>
```
# 9. Run your Application
Simply right-click on your main program, then Run As > 2 Java Application.