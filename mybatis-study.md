###  mybatis处理流程
* SqlSessionFactoryBuilder创建SqlSessionFactory实例。
  * SqlSessionFactoryBuilder委派XMLConfigBuilder类去解析mybatis-config.xml文件，并组装成Configuration实例。
  * 将Configuration实例交由DefaultSqlSessionFactory类，并将DefaultSqlSessionFactory实例化返回。
* SqlSessionFactory创建SqlSession实例。
* SqlSession执行数据库操作（insert、delete、update、select等）。
* SqlSession commit/rollback事务。
