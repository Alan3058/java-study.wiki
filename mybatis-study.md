###  mybatis处理流程
* SqlSessionFactoryBuilder创建SqlSessionFactory实例。
  * SqlSessionFactoryBuilder委派XMLConfigBuilder类去解析mybatis-config.xml文件，并组装成Configuration实例。
    * XMLConfigBuilder将xml文件流委托给XPathParser类去解析成XNode节点。XPathParser是通过java自带的jaxp方式将xml解析成Node，然后将Node包装成XNode，方便XMLConfigBuilder解析。
    * XMLConfigBuilder针对XNode节点，解析对应xml节点属性。如plugins节点解析成Interceptor拦截器集合；environments节点解析成Environment对象，等。
  * 将Configuration实例交由DefaultSqlSessionFactory类，并将DefaultSqlSessionFactory实例化返回。
* SqlSessionFactory创建SqlSession实例。
* SqlSession执行数据库操作（insert、delete、update、select等）。
* SqlSession commit/rollback事务。
