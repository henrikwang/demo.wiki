/**
* @author: zhenchao.Wang 2016-9-24 15:36:56
*/public class User {

/** 用户编号 */
private long id;

private String name;

private int age;

private Optional<Long> phone;

private Optional<String> email;

public User(String name, int age) {
this.name = name;
this.age = age;
}

String name = Optional.ofNullable(user).map(User::getName).orElse("no name");

这样当入参user不为空的时候则返回其name，否则返回no name 如我我们希望通过上面方式得到phone或email，利用上面的方式则行不通了，因为map之后返回的是Optional，我们把这种称为Optional嵌套，我们必须在map一次才能拿到我们想要的结果：
long phone = optUser.map(User::getPhone).map(Optional::get).orElse(-1L);
