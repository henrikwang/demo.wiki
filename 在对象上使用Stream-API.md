```java
public class User {
  private long id;
  private String name;
  private int age;
  private Optional<Long> phone;
  private Optional<String> email;
}
```
```java
String name = Optional.ofNullable(user).map(User::getName).orElse("no name");
```
```java
long phone = optUser.map(User::getPhone).map(Optional::get).orElse(-1L);
```