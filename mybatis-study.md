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
  * 将Configuration和Executor实例包装成SqlSession对象返回。**可以看出，实际执行数据库操作的是Executor对象，而事务由Transaction控制。**
* SqlSession执行数据库操作（insert、delete、update、select等）。
* SqlSession commit/rollback事务。
