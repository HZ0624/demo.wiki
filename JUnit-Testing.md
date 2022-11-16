# First we want to create a new file in `src/test/java` and name it as `UserRespository.java`
## So now we test the script to add new user 
```
@Test
	public void testCreateNewUser() {
		User user = new User();
		user.setUsername("goo4");
		user.setEmail("goo4@gmail.com");
		user.setPassword("goo4");
		
		User savedUser = entityManager.persistAndFlush(user); // retrive object using em
		
		assertThat(savedUser.getEmail()).isEqualTo(user.getEmail());
	}
```
![image](https://user-images.githubusercontent.com/115517864/202232776-18917253-0b47-4567-9c7e-c748cd92984d.png)

### Next we will test the keyword search 
```
@Test
	public void testSearchByKeyword() {
		String keyword = "goo";
		List<User> results = userRepo.search(keyword);
		
		assertThat(results.size()).isEqualTo(userRepo.search(keyword).size());
	}
```
![image](https://user-images.githubusercontent.com/115517864/202233339-2f235fea-8ea0-48ef-8da8-ee3cf58b7993.png)


### Next we will test find user by their email
```
@Test
	public void testFindUserByEmail() {
		String email = "goocheanhung@gmail.com";
		User user = userRepo.findUserByEmail(email);
		
		assertThat(user.getEmail()).isEqualTo(email);
	}
	
``` 
![image](https://user-images.githubusercontent.com/115517864/202233901-5f09fc1e-0845-46ce-bcd2-a25d35bc6f81.png)


### Next we will test find user by their username
```
@Test
	public void testFindUserByUsername() {
		String username = "Goo";
		User user = userRepo.findUserByUsername(username);
		
		assertThat(user.getUsername()).isEqualTo(username);
	}
```
![image](https://user-images.githubusercontent.com/115517864/202234212-f12560c6-8aca-43c4-a007-4288acca90ec.png)

### Next we will test delete user by their ID
```
@Test
	public void testDeleteUserById() {
		User user = userRepo.findUserByUsername("goo2");		
		userRepo.deleteById(user.getId()); // delete the user by id
		
		User deletedUser = userRepo.findUserByUsername("goo2"); // test retrieve it back
		
		assertThat(deletedUser).isEqualTo(null);
	}
```
![image](https://user-images.githubusercontent.com/115517864/202234777-e7d94db6-06b1-48eb-98f8-cc3fdfc0f45a.png)

### After delete "goo2", then the database will delete "goo2"
![image](https://user-images.githubusercontent.com/115517864/202235305-96fc590f-8fe5-4d14-b52e-53512d91d1fe.png)
