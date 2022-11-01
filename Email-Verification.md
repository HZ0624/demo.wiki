# Add to the pom.xml
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```
## Add your email details to your `application proprties`
```
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=bryanisawesome209@gmail.com	
spring.mail.password=2001Bryan
spring.mail.username=wko.007007@gmail.com	
spring.mail.password=uqwobekweiydynjf
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```
### Add the verification code in `UserRepository.java`
```
@Query("SELECT u FROM User u WHERE u.verificationCode = ?1")
public User findUserByVerificationCode(String code);
```
### Next Update your `User.java`
```
 public class Service {

	private static String siteURL = "http://localhost:8080";

	@Autowired
	private UserRepository userRepository;
	

	@Autowired
    private PasswordEncoder passwordEncoder;
     
    @Autowired
    private JavaMailSender mailSender;
    
    
	
	// save, update user object
	private JavaMailSender mailSender;

	// save/update user object
```
# Update the `controller.java`
```
private String getSiteURL(HttpServletRequest request) {
    String siteURL = request.getRequestURL().toString();
    return siteURL.replace(request.getServletPath(), "");
}  
 
@GetMapping("/verify")
public String verifyUser(@Param("code") String code) {
    if (Service.verify(code)) {
        return "verify_success";
    } else {
    	
    }
        return "verify_fail";
}
```
# Create two new jsp
We will create two new jsp called verify_fail.jsp and verify_success