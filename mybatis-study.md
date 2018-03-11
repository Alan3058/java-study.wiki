### mybatis问题

1. mybatis 处理流程？

1. mybatis配置文件xml处理？

2. SqlSessionFactory生成？

3. SqlSession生成？

4. SqlSession commit 和 rollback？

5. Transaction process？

6. mapping xml process？

7. plugin？

8. exception process？

9. logging process？
LogFactory工厂创建Log实例，

slf4j->commonslogging->log4j2->log4j->jdklog->nolog

10. cache module？

11. annotation？


###  mybatis例子

``` // 指定MyBatis配置文件
String configFile = "mybatis-config.xml";

// 1、指定MyBaties配置文件
InputStream inputStream = Resources.getResourceAsStream(configFile);
// 2、创建SqlSessionFactory()
SqlSessionFactory sessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
SqlSession session = null;
try {
	// 3、获取SqlSession
	session = sessionFactory.openSession();
	// 4、获取DAO接口对象
	UserMapper userMapper = session.getMapper(UserMapper.class);
	// 5、CRUD操作

	// 5.1--查询
	User user = userMapper.getUserById(1);
	session.commit();
} catch (Exception e) {
	e.printStackTrace();
} finally {
	// 6、关闭SqlSession
	if (session != null) {
		session.close();
	}
}
```

###  mybatis处理流程
* SqlSessionFactoryBuilder创建SqlSessionFactory实例。
  * SqlSessionFactoryBuilder委派XMLConfigBuilder类去解析mybatis-config.xml文件，并组装成Configuration实例。
    * XMLConfigBuilder将xml文件流委托给XPathParser类去解析成XNode节点。XPathParser通过java自带的jaxp方式将xml解析成Node，然后将Node包装成XNode，方便XMLConfigBuilder解析。
    * XMLConfigBuilder针对XNode节点，解析对应xml节点属性。如plugins节点解析成Interceptor拦截器集合；environments节点解析成Environment对象，等。
  * 将Configuration实例交由DefaultSqlSessionFactory类，并将DefaultSqlSessionFactory实例化返回。
* SqlSessionFactory创建SqlSession实例。
  * 从Configuration中获取Enviroment对象，再从Enviroment对象中获取事务工厂类TransactionFactory对应的实例对象。
  * TransactionFactory事务工厂类创建一个Transaction对象。
  * 通过ExecutorType类型创建与其对应的Executor执行器，该执行器会将事务对象包装起来。默认创建SimpleExecutor执行器。
  * 将Configuration和Executor实例包装成SqlSession对象返回。  
  **可以看出，实际执行数据库操作的是Executor对象，而事务由Transaction控制。**
* SqlSession执行数据库操作（insert、delete、update、select等）。
  * 通过id（mapper.xml文件的命名空间+sql语句的id）查找MappedStatement实例（已将sql包装起来）。
  * 将MappedStatement实例和方法入参交由Executor实例执行，返回结果。  
  **SqlSession执行数据库操作有两种方式，一种是通过mapper.xml的id直接访问，另一种是通过面向Mapper接口方式调用。Mapper接口方式首先会返回一个代理MapperProxy，实际执行方法时，通过接口的完全限定名+方法名称作为id调用SqlSession的方法，即上述步骤。这也就是为什么mapper.xml的命名空间和sql语句id要与Mapper接口的完全限定名和方法名各自对应**
* SqlSession commit/rollback事务。
