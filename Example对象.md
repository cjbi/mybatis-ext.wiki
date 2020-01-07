Example的实现主要参考了MyBatis Generator的Example使用习惯，下面以例子的形式来讲解如何使用

简单的条件查询:
```java
Example<User> example = Example.of(User.class);
example.createCriteria()
                .andEqualTo(User::getId, 1)
                .orEqualTo(User::getUsername, "张三")
                .orNotLike("avatar", "aaa")
                .orIsNull(User::getBirthday)
                .orBetween(User::getRegisterTime, new Date(), new Date())
                .orIn("mobile", Arrays.asList(111, "aaa", 222));
example.setDistinct(true);
mapper.selectByExample(example)
```
SQL语句：
```sql
select distinct id, username, birthday, register_time, avatar
from weshop_user
WHERE (id = ? and username = ? or avatar not like ? or birthday is null or register_time between ? and ? or mobile in (?, ?, ?)) 
```
多个Criteria语句:
```java
Example<User> example = Example.of(User.class);

example.or()
            .orEqualTo(User::getUsername, "bbb")
            .andEqualTo(User::getId, 2);

example.or()
           .andEqualTo(User::getUsername, "aaa");

example.and()
          .andLessThanOrEqualTo(User::getId, 1000)
          .andGreaterThanOrEqualTo(User::getId, 1);

Criteria<User> criteria = new Criteria<>();
criteria.andIsNull("mobile").andLessThan(User::getNickname,"测试");
example.and(criteria);

List<User> users = mapper.selectByExample(example);
```
SQL语句:
```sql
select  id, username, birthday, register_time, avatar
from weshop_user
WHERE  (username = ? and id = ?)
          or   (username = ?)
      and   (id <= ? and id >= ?)
      and   ( mobile is null and nickname < ? ) 
```
和[Page](https://github.com/cjbi/mybatis-ext/wiki/%E5%88%86%E9%A1%B5%E6%9F%A5%E8%AF%A2)一起使用：
```java
ThreadContext.setPage(3,10);
Example<User> example = Example.of(User.class);
example.createCriteria()
                .andEqualTo(User::getId, 1)
                .orEqualTo(User::getUsername, "张三");
example.setDistinct(true);
mapper.selectByExample(example)
```
SQL语句：
```sql
select distinct id, username, birthday, register_time, avatar
from weshop_user
WHERE ((id = ? and username = ? ) 
limit 20,10
```
不喜欢定义变量？试一试函数式DSL语法：
```java
User user = new User();
user.setUsername("张三223223333");
userMapper.createCriteria()
     .andEqualTo(User::getId, 1).andEqualTo(User::getUsername, "张三").updateSelective(user);
```
SQL语句:
```sql
UPDATE weshop_user 
SET username = ?
 WHERE ( id = ? and username = ? )
```

目前支持Example的通用方法有：
- \<S extends T\> List\<S\> selectByExample(Example\<S, Object\> example);
- \<S extends T\> int countByExample(Example\<S, Object\> example);
- \<S extends T\> int deleteByExample(Example\<S, Object\> example);
- \<S extends T\> int updateByExample(@Param("record") S record, @Param("example") Example\<S, Object\> example);
- \<S extends T\> int updateByExampleSelective(@Param("record") S record, @Param("example") Example\<S, Object\> example);

