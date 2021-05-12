# 分布式锁

# 第一章-分布式锁介绍

## 知识点-分布式锁介绍

### 1.目标

- [ ] 知道为什么要使用分布式锁

### 2.路径

1. 为什么用分布式锁
2. 场景示例
3. 分布式锁具备的条件

### 3.讲解

#### 3.1 为什么用分布式锁

​    在单机系统中，当多线程访问数据时，为了保证数据的正确性，我们一般都会采用加锁的方式，比较常见的synchronized或者ReentrantLock。他们都是由Java为我们提供的锁实现，能够让多个线程之间只能串行化执行，从而保证数据的正确性。

​    但是一旦将服务器从单机部署升级为多机部署后，则会发现Java提供的原生锁机制在多机部署下失效了。这是因为Java本身提供的锁，他们只对属于自己JVM里面的线程有效，对于其他JVM的线程是无效的。

#### 3.2 场景示例

​    现在有一个电商系统，此时只通过一台机器进行部署，当用户下单时，首先会检查库存是否足够，只有当库存足够时，才会允许进行下单。

​    为了提高系统的并发性能，因此会首先将商品库存信息预热到redis中，当用户下单时，会更新redis中的库存信息。

![image-20201013211837715](https://gitee.com/ai96/pic/raw/master/20210512145656.png)

​    此时在单线程下执行是没有任何问题的，但是假设现在某一商品库存数量为1，且同时有两个线程同时对该商品执行下单操作，线程A和线程B查询库存结果都为1，此时线程A先执行第三步更新mysql将库存数量由1变为0。但是当线程B再来执行第三步更新mysql时，库存数量会变为-1，此时库存超卖出现。

![image-20201013211029774](https://gitee.com/ai96/pic/raw/master/20210512145657.png)

​    此时要想解决超卖问题，则可以进行加锁，将2，3，4步利用synchronized或者ReentrantLock进行加锁，从而让线程排队，避免超卖问题的出现。

![image-20201013211919195](https://gitee.com/ai96/pic/raw/master/20210512145658.png)

​    但是当随着并发量的增大，此时单机部署已经无法承受这么大的并发量了，则会将系统由单机变为多机部署。

![image-20201013214025149](https://gitee.com/ai96/pic/raw/master/20210512145659.png)

​    此时假设同时有两个用户进行下单，请求分别进入两台机器中，那么这两个请求是可以同时执行的，则仍然会出现超卖问题。

​    因为不管synchronized或者ReentrantLock都是只作用于自己机器的JVM中，对其他机器的JVM无效。相当于两台不同的机器使用的是不同的两把锁，导致锁失效。

​    解决该问题的思路则需要保证不同的机器使用的是相同的一把锁，则此时需要使用分布式锁。对于分布式锁的实现，可以基于Mysql、redis、zookeeper、consule等进行实现。

#### 3.3 分布式锁具备的条件

- 互斥性：同一时刻只能有一个服务(或应用)访问资源。
- 原子性：一致性要求保证加锁和解锁的行为是原子性的。
- 安全性：锁只能被持有该锁的服务(或应用)释放。
- 容错性：在持有锁的服务崩溃时，锁仍能得到释放，避免死锁。
- 高可用：获取锁和释放锁 要高可用。
- 高性能：获取锁和释放锁的性能要好。
- 持久性：锁按业务需要自动续约/自动延期。

# 第二章-分布式锁的解决方案

## 基本环境的准备

### 1.数据库

+ tb_book

```sql
CREATE TABLE `tb_book` (
  `id` int(11) NOT NULL,
  `name` varchar(40) DEFAULT NULL,
  `stock` int(11) DEFAULT NULL,
  `version` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
 
INSERT INTO `tb_book` VALUES ('1', 'Java开发', '1', '0');
```

### 2.工程

![image-20210509214802420](https://gitee.com/ai96/pic/raw/master/20210512145700.png)

 

+ pom

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
 
    <groupId>com.itheima</groupId>
    <artifactId>lock-demo</artifactId>
    <version>1.0-SNAPSHOT</version>
 
    <!-- Spring boot 版本信息 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.1.6.RELEASE</version>
        <relativePath/>
    </parent>
 
    <properties>
        <!-- Environment Settings -->
        <java.version>1.8</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <skipTests>true</skipTests>
    </properties>
 
    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.10</version>
            <scope>provided</scope>
        </dependency>
 
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <!-- mybatis-plus begin-->
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-boot-starter</artifactId>
            <version>3.3.1</version>
        </dependency>
 
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>
        <!-- mybatis-plus end-->
 
        <!--web起步依赖-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
 
 
    </dependencies>
</project>
```

+ application.yml

```xml
server:
  port: 9002
spring:
  datasource:
    driver-class-name: com.mysql.jdbc.Driver
    url: jdbc:mysql://127.0.0.1:3306/mydb?useUnicode=true&characterEncoding=UTF-8&serverTimezone=UTC
    username: root
    password: 123456
  application:
    name: mysqlLockDemo
  redis:
    host: 127.0.0.1
    port: 6379
    database: 0
    jedis:
      pool:
        max-active: 500
        max-idle: 1000
        min-idle: 4
```

+ MyApplication

```java
package com.itheima;
 
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
 
import java.util.concurrent.locks.ReentrantLock;
 
@SpringBootApplication
@MapperScan(basePackages = {"com.itheima.mapper"})
public class MyApplication {
 
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class,args);
    }
 
    @Bean
    public ReentrantLock reentrantLock(){
        return new ReentrantLock();
    }
}
 
```

+ BookController

```java
@RestController
@RequestMapping("/book")
public class BookController {
 
    @Autowired
    private BookService bookService;
 
    @GetMapping("/updateNoLock/{id}/{saleNum}")
    public void updateNoLock(@PathVariable("id") Integer id, @PathVariable("saleNum") int saleNum) {
        bookService.updateStock(id, saleNum);
    }
}
```

+ BookService

```java
public interface BookService {
 
    /**
     * @param id
     * @param saleNum 销售数量
     */
    void updateStock(int id, int saleNum);
}
 
@Slf4j
@Service
public class BookServiceImpl implements BookService {
 
    @Autowired
    private BookMapper bookMapper;
 
    @Autowired
    private ReentrantLock reentrantLock;
 
    @Value("${server.port}")
    private String port;
 
    @Override
    @Transactional
    public void updateStock(int id, int saleNum) {
        reentrantLock.lock();
        Book book = bookMapper.selectById(id);
        if (book.getStock() > 0) {
            bookMapper.updateNoLock(id, saleNum);
        } else {
            log.info(port+"没有库存了...");
        }
        reentrantLock.unlock();
    }
}
```

+ BookMapper

```java
public interface BookMapper extends BaseMapper<Book> {
 
    @Update("update tb_book set stock=stock-#{saleNum} where id = #{id}")
    void updateNoLock(@Param("id") int id, @Param("saleNum") int saleNum);
}
```

==经过jemeter测试可以发现，库存出现了负数。相当于出现了商品超卖。==

## 知识点-数据库实现分布式锁

### 1.目标

- [ ] 掌握使用数据库实现分布式锁

### 2.路径

1. 基于数据库表实现
2. 基于条件
3. 基于version版本号

### 3.讲解

#### 3.1 基于数据库表实现

准备工作：创建tb_program表，用于记录当前哪个程序正在使用数据

```sql
、CREATE TABLE `tb_program`  (
  `program_no` varchar(100) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  PRIMARY KEY (`program_no`) USING BTREE
) ENGINE = InnoDB CHARACTER SET = utf8 COLLATE = utf8_general_ci ROW_FORMAT = Dynamic;
 
SET FOREIGN_KEY_CHECKS = 1;
```

实现步骤：

1. 程序访问数据时，将程序的编号（insert）存入tb_program表。
2. 当insert成功，代表该程序获得了锁，即可执行逻辑。
3. 当program_no相同的其他程序进行insert时，由于主键冲突会导致insert失败，则代表获取锁失败。
4. 获取锁成功的程序在逻辑执行完以后，删除该数据,代表释放锁。

#### 3.2 基于条件

​    对于分布式锁的实现，比较常见的一种就是基于MySQL乐观锁方式来完成，这种方式的思想就是利用MySQL的InnoDB引擎的行锁机制来完成。对于乐观锁的实现，又分为两种，分别为根据条件和根据版本号。

实现代码

+ BookController

```java
@RestController
@RequestMapping("/book")
public class BookController {
 
    @Autowired
    private BookService bookService;
 
    @GetMapping("/updateMysqlConditionsLock/{id}/{saleNum}")
    public void updateMysqlConditionsLock(@PathVariable("id") Integer id, @PathVariable("saleNum") int saleNum) {
        bookService.updateMysqlConditionsLock(id, saleNum);
    }
}
```

+ BookService

```java
public interface BookService {
 
    void updateMysqlConditionsLock(int id, int saleNum);
}
 
@Slf4j
@Service
public class BookServiceImpl implements BookService {
 
    @Autowired
    private BookMapper bookMapper;
 
    @Autowired
    private ReentrantLock reentrantLock;
 
    @Value("${server.port}")
    private String port;
 
 
    @Override
    public void updateMysqlConditionsLock(int id, int saleNum) {
        log.info(port+"执行了...");
        bookMapper.updateMysqlConditionsLock(id, saleNum);
    }
}
```

+ BookMapper

```java
public interface BookMapper extends BaseMapper<Book> {
    @Update("update tb_book set stock=stock-#{saleNum} where id = #{id} and stock-#{saleNum}>=0")
    void updateMysqlConditionsLock(@Param("id") int id, @Param("saleNum") int saleNum);
}
```

 

通过Jemeter进行并发测试，可以发现其已经可以保证库存不会被扣减超卖。

#### 2.1.3 基于version版本号

​    有时我们并没有一些特定的条件让我们去进行判断。此时就会在数据表中新增一个字段版本字段version来进行数据并发控制。

![image-20200814184726923](https://gitee.com/ai96/pic/raw/master/20210512145701.png)

+ BookController

```java
@RestController
@RequestMapping("/book")
public class BookController {
 
    @Autowired
    private BookService bookService;
 
    @GetMapping("/updateByVersion/{id}/{saleNum}")
    public void updateByVersion(@PathVariable("id") Integer id, @PathVariable("saleNum") int saleNum) {
        bookService.updateByVersion(id, saleNum);
    }
}
```

+ BookService

```java
public interface BookService {
 
    void updateByVersion(int id, int saleNum);
}
```

+

```java
@Slf4j
@Service
public class BookServiceImpl implements BookService {
 
    @Autowired
    private BookMapper bookMapper;
 
    @Autowired
    private ReentrantLock reentrantLock;
 
    @Value("${server.port}")
    private String port;
 
 
    @Override
    public void updateByVersion(int id, int saleNum) {
        Book book = bookMapper.selectById(id);
        log.info(port+"执行了...pre"+book.getStock());
        if (book.getStock() > 0) {
            log.info(port+"执行了..."+book.getStock());
            bookMapper.updateByVersion(id, saleNum,book.getVersion());
        }
    }
}
```

+

```java
public interface BookMapper extends BaseMapper<Book> {
    @Update("update tb_book set stock=stock-#{saleNum}, version=version+1 where id = #{id} and version=#{version}")
    void updateByVersion(@Param("id") int id, @Param("saleNum") int saleNum,@Param("version") int version);
}
```

最终运行结果可以发现，只会有一个线程能够修改成功，另外一个修改失败。并且版本号进行了加1。

 

## 知识点-zookeeper分布式锁

### 1.目标

- [ ] 掌握使用zookeeper实现分布式锁

### 2.路径

1. 实现思想
2. 实现原理
3. 低效锁实现(自己封装)
4. 高效锁实现(自己封装)
5. 使用Curator实现

### 3.讲解

#### 3.1 实现思想

​    对于分布式锁的实现，zookeeper天然携带的一些特性能够很完美的实现分布式锁。其内部主要是利用znode节点特性和watch机制完成。

##### 3.1.1 znode节点

​    在zookeeper中节点会分为四类，分别是：

- 持久节点：一旦创建，则永久存在于zookeeper中，除非手动删除。
- 持久有序节点：一旦创建，则永久存在于zookeeper中，除非手动删除。同时每个节点都会默认存在节点序号，每个节点的序号都是有序递增的。如demo000001、demo000002.....demo00000N。
- 临时节点：当节点创建后，一旦服务器重启或宕机，则被自动删除。
- 临时有序节点：当节点创建后，一旦服务器重启或宕机，则被自动删除。同时每个节点都会默认存在节点序号，每个节点的序号都是有序递增的。如demo000001、demo000002.....demo00000N。

##### 3.1.2 watch监听机制

​    watch监听机制主要用于监听节点状态变更，用于后续事件触发，假设当B节点监听A节点时，一旦A节点发生修改、删除、子节点列表发生变更等事件，B节点则会收到A节点改变的通知，接着完成其他额外事情。

![image-20200813145543398](https://gitee.com/ai96/pic/raw/master/20210512145702.png)

#### 3.2 实现原理

​    其实现思想是当某个线程要对方法加锁时，首先会在zookeeper中创建一个与当前方法对应的父节点，接着每个要获取当前方法的锁的线程，都会在父节点下创建一个临时有序节点，因为节点序号是递增的，所以后续要获取锁的线程在zookeeper中的序号也是逐次递增的。根据这个特性，当前序号最小的节点一定是首先要获取锁的线程，因此可以规定序号最小的节点获得锁。所以，每个线程再要获取锁时，可以判断自己的节点序号是否是最小的，如果是则获取到锁。当释放锁时，只需将自己的临时有序节点删除即可。

![image-20200813145612295](https://gitee.com/ai96/pic/raw/master/20210512145703.png)

根据上图，在并发下，每个线程都会在对应方法节点下创建属于自己的临时节点，且每个节点都是临时且有序的。那么zookeeper又是如何有序的将锁分配给不同线程呢？ 这里就应用到了watch监听机制。每当添加一个新的临时节点时，其都会基于watcher机制监听着它本身的前一个节点等待前一个节点的通知，当前一个节点删除时，就轮到它来持有锁了。然后依次类推。

![image-20200813145626920](https://gitee.com/ai96/pic/raw/master/20210512145704.png)

 

#### 3.3低效锁实现

​    在通过zookeeper实现分布式锁时，有另外一种实现的写法，这种也是非常常见的，但是它的效率并不高，此处可以先对这种实现方式进行探讨。

![image-20200813145905753](https://gitee.com/ai96/pic/raw/master/20210512145705.png)

​    此种实现方式，只会存在一个锁节点。当创建锁节点时，如果锁节点不存在，则创建成功，代表当前线程获取到锁，如果创建锁节点失败，代表已经有其他线程获取到锁，则该线程会监听锁节点的释放。当锁节点释放后，则继续尝试创建锁节点加锁。

##### 3.3.1 实现

+ pom.xml

```xml
        <!--zookeeper-->
        <dependency>
            <groupId>org.apache.zookeeper</groupId>
            <artifactId>zookeeper</artifactId>
            <version>3.4.11</version>
            <exclusions>
                <exclusion>
                    <groupId>org.slf4j</groupId>
                    <artifactId>slf4j-log4j12</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>com.101tec</groupId>
            <artifactId>zkclient</artifactId>
            <version>0.10</version>
            <exclusions>
                <exclusion>
                    <artifactId>slf4j-log4j12</artifactId>
                    <groupId>org.slf4j</groupId>
                </exclusion>
            </exclusions>
        </dependency>
```

+ AbstractLock

```java
package com.itheima.lock.zk;
 
import lombok.extern.slf4j.Slf4j;
import org.I0Itec.zkclient.ZkClient;
@Slf4j
public abstract class AbstractLock {
 
    //zookeeper服务器地址
    public static final String ZK_SERVER_ADDR="127.0.0.1:2181";
 
    //zookeeper超时时间
    public static final int CONNECTION_TIME_OUT=30000;
    public static final int SESSION_TIME_OUT=30000;
 
    //创建zk客户端
    protected ZkClient zkClient = new ZkClient(ZK_SERVER_ADDR,SESSION_TIME_OUT,CONNECTION_TIME_OUT);
 
    /**
     * 获取锁
     * @return
     */
    public abstract boolean tryLock();
 
    /**
     * 等待加锁
     */
    public abstract void waitLock();
 
    /**
     * 释放锁
     */
    public abstract void releaseLock();
 
   //加锁实现
    public void getLock() {
 
        String threadName = Thread.currentThread().getName();
 
        if (tryLock()){
           log.info(threadName+":   获取锁成功");
        }else {
            log.info(threadName+":   等待获取锁");
            waitLock();
            getLock();
        }
    }
}
```

+ LowLock

```java
public class LowLock extends AbstractLock {
 
    private static final String LOCK_NODE="/lock_node";
 
    private CountDownLatch countDownLatch;
 
    @Override
    public boolean tryLock() {
        if (zkClient == null){
            return false;
        }
 
        try {
            zkClient.createEphemeral(LOCK_NODE);
            return true;
        } catch (Exception e) {
            return false;
        }
    }
 
    @Override
    public void waitLock() {
 
        //注册监听
        IZkDataListener listener = new IZkDataListener() {
 
            //节点数据改变触发
            @Override
            public void handleDataChange(String dataPath, Object data) throws Exception {
 
            }
 
            //节点删除触发
            @Override
            public void handleDataDeleted(String dataPath) throws Exception {
                if (countDownLatch != null){
                    countDownLatch.countDown();
                }
            }
        };
        zkClient.subscribeDataChanges(LOCK_NODE,listener);
 
        //如果节点存在，则线程阻塞等待
        if (zkClient.exists(LOCK_NODE)){
            countDownLatch = new CountDownLatch(1);
            try {
                countDownLatch.await();
                System.out.println(Thread.currentThread().getName()+":  等待获取锁");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
 
        //节点不存在，删除监听
        zkClient.unsubscribeDataChanges(LOCK_NODE,listener);
 
    }
 
    @Override
    public void releaseLock() {
        System.out.println(Thread.currentThread().getName()+":    释放锁");
        zkClient.delete(LOCK_NODE);
        zkClient.close();
 
    }
}
```

 

##### 3.3.2 羊群效应

​    这种方案的低效点就在于，只有一个锁节点，其他线程都会监听同一个锁节点，一旦锁节点释放后，其他线程都会收到通知，然后竞争获取锁节点。这种大量的通知操作会严重降低zookeeper性能，对于这种由于一个被watch的znode节点的变化，而造成大量的通知操作，叫做羊群效应。

![image-20200813160433873](https://gitee.com/ai96/pic/raw/master/20210512145706.png)

#### 3.4 高效锁实现

##### 3.4.1 实现

​    为了避免羊群效应的出现，业界内普遍的解决方案就是，让获取锁的线程产生排队，后一个监听前一个，依次排序。推荐使用这种方式实现分布式锁。

![image-20200813163254367](https://gitee.com/ai96/pic/raw/master/20210512145707.png)

​    按照上述流程会在根节点下为每一个等待获取锁的线程创建一个对应的临时有序节点，序号最小的节点会持有锁，并且后一个节点只监听其前面的一个节点，从而可以让获取锁的过程有序且高效。

![image-20200813163324664](https://gitee.com/ai96/pic/raw/master/20210512145708.png)

1）定义HighLock类

1.判断父节点是否存在，父节点不存在，创建持久节点

2.如果当前节点不存在，则在父节点下创建第一个临时有序节点

3.如果当前节点存在，则获取父节点下的子节点列表

4.对子节点列表进行排序

5.判断当前节点是否为父节点下序号最小的节点

6.是序号最小的节点，则加锁成功

7.如果不是序号最小的节点，则对前置节点进行赋值

```java
package com.itheima.lock.zk;
 
import org.I0Itec.zkclient.IZkDataListener;
 
import java.util.Collections;
import java.util.List;
import java.util.concurrent.CountDownLatch;
 
public class HighLock extends AbstractLock {
 
    private static String PARENT_NODE_PATH = "";
 
    public HighLock(String parentNodePath) {
        PARENT_NODE_PATH = parentNodePath;
    }
 
    //当前节点路径
    private String currentNodePath;
 
    //前一个节点的路径
    private String preNodePath;
 
    private CountDownLatch countDownLatch;
 
    @Override
    public boolean tryLock() {
 
        //判断父节点是否存在
        if (!zkClient.exists(PARENT_NODE_PATH)) {
            //父节点不存在，创建持久节点
            try {
                zkClient.createPersistent(PARENT_NODE_PATH);
            } catch (Exception e) {
            }
        }
        //创建第一个临时有序节点
        if (currentNodePath == null || "".equals(currentNodePath)) {
            //在父节点下创建临时有序节点
            currentNodePath = zkClient.createEphemeralSequential(PARENT_NODE_PATH + "/", "lock");
        }
 
        //不是第一个临时有序节点
        //获取父节点下的所有子节点列表
        List<String> childrenNodeList = zkClient.getChildren(PARENT_NODE_PATH);
 
        //因为有序号，所以进行升序排序
        Collections.sort(childrenNodeList);
 
        //判断是否加锁成功，当前节点是否为父节点下序号最小的节点
        if (currentNodePath.equals(PARENT_NODE_PATH + "/" + childrenNodeList.get(0))) {
            //当前节点是序号最小的节点
            return true;
        } else {
            //当前节点不是序号最小的节点，获取其前置节点，并赋值
            int length = PARENT_NODE_PATH.length();
            int currentNodeNumber = Collections.binarySearch(childrenNodeList, currentNodePath.substring(length + 1));
            preNodePath = PARENT_NODE_PATH + "/" + childrenNodeList.get(currentNodeNumber - 1);
        }
 
        return false;
    }
 
    @Override
    public void waitLock() {
        //注册监听
        IZkDataListener listener = new IZkDataListener() {
            @Override
            public void handleDataChange(String dataPath, Object data) throws Exception {
 
            }
 
            @Override
            public void handleDataDeleted(String dataPath) throws Exception {
                if (countDownLatch != null) {
                    countDownLatch.countDown();
                }
            }
        };
        zkClient.subscribeDataChanges(preNodePath, listener);
 
        //判断前置节点是否存在，存在则阻塞
        if (zkClient.exists(preNodePath)) {
 
            countDownLatch = new CountDownLatch(1);
            try {
                countDownLatch.await();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        } else {
            //删除监听
            zkClient.unsubscribeDataChanges(preNodePath, listener);
        }
 
 
    }
 
 
    @Override
    public void releaseLock() {
        zkClient.delete(currentNodePath);
        zkClient.close();
    }
}
```

##### 3.4.2 锁失效问题

1）修改BookMapper，添加修改语句

```java
@Update("update tb_book set stock=stock-#{saleNum} where id = #{id}")
void updateNoLock(@Param("id") int id, @Param("saleNum") int saleNum);
```

2）修改BookServiceImpl

```java
@Override
@Transactional
public void updateStock(int id, int saleNum) {
 
    String methodName = Thread.currentThread().getStackTrace()[0].getMethodName();
    AbstractLock lock = new HighLock("/"+methodName);
 
    lock.getLock();
 
    Book book = bookMapper.selectById(id);
 
    if (book.getStock()>0){
        bookMapper.updateNoLock(id,saleNum);
        System.out.println("库存扣减成功");
    }else {
        System.out.println("没有库存了");
    }
 
    lock.releaseLock();
 
}
```

​    此时通过Jemeter测试，发现仍然出现了超卖。那么问题出现在哪里了呢？ 当前不管使用分布式锁还是JVM提供的锁都是控制不住超卖的(sync、redis、zookeeper)。

​    当把事务去掉，再通过jemeter进行测试，可以发现已经可以控制住超卖问题了。

​    其实原因就出现在@Transactional事务上。在业务层上，首先会开启事务，然后加锁、进行业务操作、释放锁，最后才会进行事务提交。 此时因为锁是先释放，那么其他线程就可以获取到锁再来执行该方法，但之前的事务还并未提交，那么后进来的事务当查询时，库存数量仍然满足条件。 因此最终出现超卖问题。这就业锁失效的问题。

​    对于该问题的解决，第一种方式：将自动事务更改为手动控制事务。 第二种：将锁操作上移到表现层。 开发中，常见的是使用第二种方式进行解决。

#### 3.5使用Curator实现

##### 3.5.1实现思想

核心思想：当客户端要获取锁，则创建节点，使用完锁，则删除该节点。

1. 客户端获取锁时，在lock节点下创建临时顺序节点。
2. 然后获取lock下面的所有子节点，客户端获取到所有的子节点之后，如果发现自己创建的子节点序号最小，那么就认为该客户端获取到了锁。使用完锁后，将该节点删除。
3. 如果发现自己创建的节点并非lock所有子节点中最小的，说明自己还没有获取到锁，此时客户端需要找到比自己小的那个节点，同时对其注册事件监听器，监听删除事件。
4. 如果发现比自己小的那个节点被删除，则客户端的Watcher会收到相应通知，此时再次判断自己创建的节点
   是否是lock子节点中序号最小的，如果是则获取到了锁，如果不是则重复以上步骤继续获取到比自己小的一个节点并注册监听。 

##### 3.5.2Curator分布式锁的类型

- InterProcessMutex：分布式可重入排它锁  。此锁可以重入，但是重入几次需要释放几次。是通过在zookeeper的某路径节点下创建临时序列节点来实现分布式锁，即每个线程（跨进程的线程）获取同一把锁前，都需要在同样的路径下创建一个节点，节点名字由uuid + 递增序列组成。而通过对比自身的序列数是否在所有子节点的第一位，来判断是否成功获取到了锁。当获取锁失败时，它会添加watcher来监听前一个节点的变动情况，然后进行等待状态。直到watcher的事件生效将自己唤醒，或者超时时间异常返回。
- InterProcessSemaphoreMutex：分布式排它锁（非可重入锁）  。是一种不可重入的互斥锁，也就意味着即使是同一个线程也无法在持有锁的情况下再次获得锁，所以需要注意，不可重入的锁很容易在一些情况导致死锁。
- InterProcessReadWriteLock：分布式读写锁  。读锁和读锁不互斥，只要有写锁就互斥。
- InterProcessMultiLock：将多个锁作为单个实体管理的容器 

##### 3.5.3代码实现

+ CuratorLockConfig

```java
package com.itheima.lock.zk.curator;
 
import org.apache.curator.framework.CuratorFramework;
import org.apache.curator.framework.CuratorFrameworkFactory;
import org.apache.curator.framework.recipes.locks.InterProcessMutex;
import org.apache.curator.retry.ExponentialBackoffRetry;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;
 
/**
* @Description:
* @author: yp
*/
@Configuration
public class CuratorLockConfig {
 
    //private String zkUrl = "192.168.133.129:2181,192.168.133.129:2182,192.168.133.129:2183";
    private String  zkUrl= "127.0.0.1:2181";
    // session 超时时间
    private int timeOut = 60000;
    // zkclient 重试间隔时间
    private int baseSleepTimeMs = 5000;
    //zkclient 重试次数
    private int retryCount = 5;
 
    @Bean
    public CuratorFramework client(){
        CuratorFramework  client = CuratorFrameworkFactory
                .builder()
                .connectString(zkUrl)
                .sessionTimeoutMs(timeOut)
                .retryPolicy(new ExponentialBackoffRetry(baseSleepTimeMs, retryCount))
                .build();
        client.start();
        return client;
    }
 
    /**
     * 分布式可重入排它锁
     * @param client
     * @return
     */
    @Bean
    public InterProcessMutex interProcessMutex(CuratorFramework client){
        return new InterProcessMutex(client,"/lock");
    }
 
}
 
```

+ BookService

```java
    @Autowired
    private InterProcessMutex lock;
    @Override
    public void updateByZkCuratorLock(int id, int saleNum) {
        try {
            lock.acquire();
            Book book = bookMapper.selectById(id);
            if (book.getStock() > 0) {
                bookMapper.updateByZkCuratorLock(id, saleNum);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }finally {
            try {
                lock.release();
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
```

+ BookMapper

```java
@Update("update tb_book set stock=stock-#{saleNum} where id = #{id}")
void updateByZkCuratorLock(@Param("id") int id, @Param("saleNum") int saleNum);
```

 

 

## 知识点-Redis实现分布式锁

### 1.目标

- [ ] 掌握Redis实现分布式锁

### 2.路径

1. 原生Redis实现分布式锁
2. Redisson实现分布式锁

### 3.讲解

#### 3.1 原生Redis实现分布式锁

##### 3.1.1 原理&实现

​    分布式锁的一个很重要的特性就是互斥性，同一时间内多个调用方加锁竞争，只能有一个调用方加锁成功。而redis是基于单线程模型的，可以利用这个特性让调用方的请求排队，对于并发请求，只会有一个请求能获取到锁。

​    redis实现分布式锁也很简单，基于客户端的几个API就可以完成，主要涉及三个核心API：

- setNx()：向redis中存key-value，只有当key不存在时才会设置成功，否则返回0。用于体现互斥性。

- expire()：设置key的过期时间，用于避免死锁出现。

- delete()：删除key，用于释放锁。

1）编写工具类实现加锁

​    通过jedis.set进行加锁，如果返回值是OK，代表加锁成功

​    如果加锁失败，则自旋不断尝试获取锁，同时在一定时间内如果仍没有获取到锁，则退出自旋，不再尝试获取锁。

​    requestId：用于标识当前每个线程自己持有的锁标记

```java
public class SingleRedisLockUtil {
 
    JedisPool jedisPool = new JedisPool("192.168.200.150",6379);
 
    //锁过期时间
    protected long internalLockLeaseTime = 30000;
 
    //获取锁的超时时间
    private long timeout = 999999;
 
    /
     * 加锁
     * @param lockKey 锁键
     * @param requestId 请求唯一标识
     * @return
     */
    SetParams setParams = SetParams.setParams().nx().px(internalLockLeaseTime);
 
    public boolean tryLock(String lockKey, String requestId){
 
        String threadName = Thread.currentThread().getName();
 
        Jedis jedis = this.jedisPool.getResource();
 
        Long start = System.currentTimeMillis();
 
        try{
            for (;;){
                String lockResult = jedis.set(lockKey, requestId, setParams);
                if ("OK".equals(lockResult)){
                    System.out.println(threadName+":   获取锁成功");
                    return true;
                }
                //否则循环等待，在timeout时间内仍未获取到锁，则获取失败
                System.out.println(threadName+":   获取锁失败，等待中");
                long l = System.currentTimeMillis() - start;
                if (l>=timeout) {
                    return false;
                }
                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }finally {
            jedis.close();
        }
 
    }
}
```

2）编写工具类实现解锁

​    解锁时，要避免当前线程将别人的锁释放掉。假设线程A加锁成功，当过了一段时间线程A来解锁，但线程A的锁已经过期了，在这个时间节点，线程B也来加锁，因为线程A的锁已经过期，所以线程B时可以加锁成功的。此时，就会出现问题，线程A将线程B的锁给释放了。

​    对于这个问题，就需要使用到加锁时的requestId。当解锁时要判断当前锁键的value与传入的value是否相同，相同的话，则代表是同一个人，可以解锁。否则不能解锁。

​    但是对于这个操作，有非常多的人，会先查询做对比，接着相同则删除。虽然思路是对的，但是忽略了一个问题，原子性。判断与删除分成两步执行，则无法保证原子性，一样会出现问题。所以解锁时不仅要保证加锁和解锁是同一个人还要保证解锁的原子性。因此结合lua脚本完成查询&删除操作。

```java
/
     * 解锁
     * @param lockKey 锁键
     * @param requestId 请求唯一标识
     * @return
     */
public boolean releaseLock(String lockKey,String requestId){
 
    String threadName = Thread.currentThread().getName();
    System.out.println(threadName+"：释放锁");
    Jedis jedis = this.jedisPool.getResource();
 
    String lua =
        "if redis.call('get',KEYS[1]) == ARGV[1] then" +
        "   return redis.call('del',KEYS[1]) " +
        "else" +
        "   return 0 " +
        "end";
 
    try {
        Object result = jedis.eval(lua, Collections.singletonList(lockKey),
                                   Collections.singletonList(requestId));
        if("1".equals(result.toString())){
            return true;
        }
        return false;
    }finally {
        jedis.close();
    }
 
}
```

3）编写测试类

```java
public class LocalTest {
 
    public static void main(String[] args) {
 
        //模拟多个5个客户端
        for (int i=0;i<5;i++) {
            Thread thread = new Thread(new LockRunnable());
            thread.start();
        }
    }
 
    private static class LockRunnable implements Runnable {
        @Override
        public void run() {
 
            SingleRedisLock singleRedisLock = new SingleRedisLock();
 
            String requestId = UUID.randomUUID().toString();
            boolean lockResult = singleRedisLock.tryLock("lock", requestId);
            if (lockResult){
 
                try {
                    TimeUnit.SECONDS.sleep(5);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
 
            singleRedisLock.releaseLock("lock",requestId);
        }
    }
}
```

​    此时可以发现，多线程会竞争同一把锁，且没有获取获取到锁的线程会自旋不断尝试去获取锁。每当一个线程将锁释放后，则会有另外一个线程持有锁。依次类推。

##### 3.1.2 单节点问题

- 锁续期

​    当对业务进行加锁时，锁的过期时间，绝对不能想当然的设置一个值。假设线程A在执行某个业务时加锁成功并设置锁过期时间。但该业务执行时间过长，业务的执行时间超过了锁过期时间，那么在业务还没执行完时，锁就自动释放了。接着后续线程就可以获取到锁，又来执行该业务。就会造成线程A还没执行完，后续线程又来执行，导致同一个业务逻辑被重复执行。因此对于锁的超时时间，需要结合着业务执行时间来判断，让锁的过期时间大于业务执行时间。

​    上面的方案是一个基础解决方案，但是仍然是有问题的。

​    业务执行时间的影响因素太多了，无法确定一个准确值，只能是一个估值。无法百分百保证业务执行期间，锁只能被一个线程占有。

​    如想保证的话，可以在创建锁的同时创建一个守护线程，同时定义一个定时任务每隔一段时间去为未释放的锁增加过期时间。当业务执行完，释放锁后，再关闭守护线程。 这种实现思想可以用来解决锁续期。

![image-20200814191356203](https://gitee.com/ai96/pic/raw/master/20210512145709.png)

- 服务单点&集群问题

​    在单点redis虽然可以完成锁操作，可一旦redis服务节点挂掉了，则无法提供锁操作。

​    在生产环境下，为了保证redis高可用，会采用异步复制方法进行主从部署。当主节点写入数据成功，会异步的将数据复制给从节点，并且当主节点宕机，从节点会被提升为主节点继续工作。假设主节点写入数据成功，在没有将数据复制给从节点时，主节点宕机。则会造成提升为主节点的从节点中是没有锁信息的，其他线程则又可以继续加锁，导致互斥失效。

![image-20200814191418648](https://gitee.com/ai96/pic/raw/master/20210512145710.png)

#### 3.2 Redisson实现分布式锁

​    redisson是redis官网推荐实现分布式锁的一个第三方类库。其内部完成的功能非常强大，对各种锁都有实现，同时对于使用者来说非常简单，让使用者能够将更多的关注点放在业务逻辑上。此处重点利用Redisson解决单机Redis锁产生的两个问题。

##### 3.2.1 Redisson原理

![image-20210509221122059](https://gitee.com/ai96/pic/raw/master/20210512145711.png)

**加锁和释放锁**

1)加锁：

```lua
if (redis.call('exists', KEYS[1]) == 0) then
        redis.call('hset', KEYS[1], ARGV[2], 1);
         redis.call('pexpire', KEYS[1], ARGV[1]);
         return nil;
          end;
if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then
        redis.call('hincrby', KEYS[1], ARGV[2], 1);
        redis.call('pexpire', KEYS[1], ARGV[1]);
        return nil;
        end;
return redis.call('pttl', KEYS[1]);
```

将业务封装在lua中发给redis，保障业务执行的原子性。

第1个if表示执行加锁，会先判断要加锁的key是否存在，不存在就加锁。

当第1个if执行，key存在的时候，会执行第2个if，第2个if会获取第1个if对应的key剩余的有效时间，然后会进入while循环，不停的尝试加锁。

 

2)释放锁：

```lua
if (redis.call('exists', KEYS[1]) == 0) then
       redis.call('publish', KEYS[2], ARGV[1]);
        return 1;
        end;
if (redis.call('hexists', KEYS[1], ARGV[3]) == 0) then
     return nil;
     end;
local counter = redis.call('hincrby', KEYS[1], ARGV[3], -1);
if (counter > 0) then
     redis.call('pexpire', KEYS[1], ARGV[2]);
     return 0;
else redis.call('del', KEYS[1]);
     redis.call('publish', KEYS[2], ARGV[1]);
     return 1;
     end;
return nil;
```

​    执行lock.unlock(),每次都对myLock数据结构中的那个加锁次数减1。如果发现加锁次数是0了，说明这个客户端已经不再持有锁了，此时就会用：“del myLock”命令，从redis里删除这个key,另外的客户端2就可以尝试完成加锁了。

**Wath Dog的自动延期机制**

​    如果拿到分布式锁的节点宕机，且这个锁正好处于锁住的状态时，会出现锁死的状态，为了避免这种情况的发生，锁都会设置一个过期时间。这样也存在一个问题，加入一个线程拿到了锁设置了30s超时，在30s后这个线程还没有执行完毕，锁超时释放了，就会导致问题，Redisson给出了自己的答案，就是 watch dog 自动延期机制。
Redisson提供了一个监控锁的看门狗，它的作用是在Redisson实例被关闭前，不断的延长锁的有效期，也就是说，如果一个拿到锁的线程一直没有完成逻辑，那么看门狗会帮助线程不断的延长锁超时时间，锁不会因为超时而被释放。
​    默认情况下，看门狗的续期时间是30s，也可以通过修改config.lockWatchdogTimeout来另行指定。
另外Redisson 还提供了可以指定leaseTime参数的加锁方法来指定加锁的时间。超过这个时间后锁便自动解开了，不会延长锁的有效期。

1. watch dog 在当前节点存活时每10s给分布式锁的key续期 30s；
2. watch dog 机制启动，且代码中没有释放锁操作时，watch dog 会不断的给锁续期；

 

##### 3.2.2实现

+ pom

```xml
        <dependency>
            <groupId>redis.clients</groupId>
            <artifactId>jedis</artifactId>
            <version>3.0.1</version>
        </dependency>
 
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-pool2</artifactId>
        </dependency>
 
 
        <!--Redis分布式锁-->
        <dependency>
            <groupId>org.redisson</groupId>
            <artifactId>redisson-spring-boot-starter</artifactId>
            <version>3.13.1</version>
        </dependency>
```

+ RedisConfig

```java
package com.itheima.lock.redisson;
 
import org.redisson.Redisson;
import org.redisson.api.RedissonClient;
import org.redisson.config.Config;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
 
import java.io.IOException;
 
 
@Configuration
public class RedisConfig {
 
    @Value("${spring.redis.host}")
    private String host;
 
    @Value("${spring.redis.port}")
    private String port;
 
    /**
     * RedissonClient 单机配置
     * @return
     * @throws IOException
     */
    @Bean
    public RedissonClient redisClient() throws IOException {
        RedissonClient redissonClient;
        Config config = new Config();
        String url = "redis://" + host + ":" + port;
        config.useSingleServer().setAddress(url);
        try {
            redissonClient = Redisson.create(config);
            return redissonClient;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
 
 
    /**
     * RedissonClient 集群配置
     * @return
     * @throws IOException
     */
    /*@Bean
    public RedissonClient redisClient() throws IOException {
        //1.加载配置文件
        ClassPathResource resource = new ClassPathResource("redisson.yml");
        //2.解析配置文件
        Config config = Config.fromYAML(resource.getInputStream());
        //3.创建RedissonClient
        return Redisson.create(config);
    }*/
 
 
 
}
```

+ RedissonLock

```java
package com.itheima.lock.redisson;
 
import org.redisson.api.RLock;
import org.redisson.api.RedissonClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
 
import java.util.concurrent.TimeUnit;
 
 
@Component
public class RedissonLock {
 
    @Autowired
    private RedissonClient redissonClient;
 
    /***
     * 加锁,会一直循环加锁，直到拿到锁
     * @param lockkey
     * @return
     */
    public RLock lock(String lockkey) {
        RLock lock = redissonClient.getLock(lockkey);
        lock.lock();
        return lock;
    }
    /***
     * 加锁,在指定时间内自动释放锁
     * @param lockkey
     * @return
     */
 
    public RLock lock(String lockkey, long timeout) {
        RLock lock = redissonClient.getLock(lockkey);
        lock.lock(timeout,TimeUnit.SECONDS);
        return lock;
    }
 
    /***
     * 加锁,在指定时间内自动释放锁(指定单位)
     * @param lockkey
     * @return
     */
 
    public RLock lock(String lockkey, long timeout, TimeUnit unit) {
        RLock lock = redissonClient.getLock(lockkey);
        lock.lock(timeout,unit);
        return lock;
    }
 
    /***
     * 加锁,在指定时间内拿不到锁就会放弃,如果拿到锁，锁最终有效时间为leasetime
     * @param lockkey
     * @return
     */
 
    public boolean tryLock(String lockkey, long timeout, long leasetime, TimeUnit unit) {
        return false;
    }
 
    /****
     * 解锁
     * @param lockkey
     */
 
    public void unLock(String lockkey) {
        RLock lock = redissonClient.getLock(lockkey);
        lock.unlock();
    }
 
    /***
     * 解锁
     * @param lock
     */
 
    public void unLocke(RLock lock) {
        lock.unlock();
    }
}
 
```

 

 

#### 3.3 红锁

​    当在单点redis中实现redis锁时，一旦redis服务器宕机，则无法进行锁操作。因此会考虑将redis配置为主从结构，但在主从结构中，数据复制是异步实现的。假设在主从结构中，master会异步将数据复制到slave中，一旦某个线程持有了锁，在还没有将数据复制到slave时，master宕机。则slave会被提升为master，但被提升为slave的master中并没有之前线程的锁信息，那么其他线程则又可以重新加锁。

##### 3.3.1 redlock算法

​    redlock是一种基于多节点redis实现分布式锁的算法，可以有效解决redis单点故障的问题。官方建议搭建五台redis服务器对redlock算法进行实现。

​    在redis官网中，对于redlock算法的实现思想也做了详细的介绍。地址：https://redis.io/topics/distlock。整个实现过程分为五步：

1）记录获取锁前的当前时间

2）使用相同的key，value获取所有redis实例中的锁，并且设置获取锁的时间要远远小于锁自动释放的时间。假设锁自动释放时间是10秒，则获取时间应在5-50毫秒之间。通过这种方式避免客户端长时间等待一个已经关闭的实例，如果一个实例不可用了，则尝试获取下一个实例。

3）客户端通过获取所有实例的锁后的时间减去第一步的时间，得到的差值要小于锁自动释放时间，避免拿到一个已经过期的锁。并且要有超过半数的redis实例成功获取到锁，才算最终获取锁成功。如果不是超过半数，有可能出现多个客户端重复获取到锁，导致锁失效。

4）当已经获取到锁，那么它的真正失效时间应该为：过期时间-第三步的差值。

5）如果客户端获取锁失败，则在所有redis实例中释放掉锁。为了保证更高效的获取锁，还可以设置重试策略，在一定时间后重新尝试获取锁，但不能是无休止的，要设置重试次数。

​    虽然通过redlock能够更加有效的防止redis单点问题，但是仍然是存在隐患的。假设redis没有开启持久化，clientA获取锁后，所有redis故障重启，则会导致clientA锁记录消失，clientB仍然能够获取到锁。这种情况虽然发生几率极低，但并不能保证肯定不会发生。

​    保证的方案就是开始AOF持久化，但是要注意同步的策略，使用每秒同步，如果在一秒内重启，仍然数据丢失。使用always又会造成性能急剧下降。

​    官方推荐使用默认的AOF策略即每秒同步，且在redis停掉后，要在ttl时间后再重启。 缺点就是ttl时间内redis无法对外提供服务。

##### 3.3.2 实现

redisson对于红锁的实现已经非常完善，通过其内部提供的api既可以完成红锁的操作。

+ RedissonRedLockConfig

```java
package com.itheima.lock.redisson;
 
import org.redisson.Redisson;
import org.redisson.RedissonRedLock;
import org.redisson.api.RLock;
import org.redisson.api.RedissonClient;
import org.redisson.config.Config;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
 
import java.io.IOException;
 
@Configuration
public class RedissonRedLockConfig {
 
 
    @Bean
    public RedissonClient redisClient01() throws IOException {
        RedissonClient redissonClient;
        Config config = new Config();
        String url = "redis://192.168.200.150:7000";
        config.useSingleServer().setAddress(url);
        try {
            redissonClient = Redisson.create(config);
            return redissonClient;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
 
    @Bean
    public RedissonClient redisClient02() throws IOException {
        RedissonClient redissonClient;
        Config config = new Config();
        String url = "redis://192.168.200.150:7001";
        config.useSingleServer().setAddress(url);
        try {
            redissonClient = Redisson.create(config);
            return redissonClient;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
 
    @Bean
    public RedissonClient redisClient03() throws IOException {
        RedissonClient redissonClient;
        Config config = new Config();
        String url = "redis://192.168.200.150:7003";
        config.useSingleServer().setAddress(url);
        try {
            redissonClient = Redisson.create(config);
            return redissonClient;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
    @Bean
    public RedissonClient redisClient04() throws IOException {
        RedissonClient redissonClient;
        Config config = new Config();
        String url = "redis://192.168.200.150:7004";
        config.useSingleServer().setAddress(url);
        try {
            redissonClient = Redisson.create(config);
            return redissonClient;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
    @Bean
    public RedissonClient redisClient05() throws IOException {
        RedissonClient redissonClient;
        Config config = new Config();
        String url = "redis://192.168.200.150:7004";
        config.useSingleServer().setAddress(url);
        try {
            redissonClient = Redisson.create(config);
            return redissonClient;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
 
    public RedissonRedLock initRedissonClient(String lockKey){
        Config config1 = new Config();
        config1.useSingleServer().setAddress("redis://192.168.200.150:7000").setDatabase(0);
        RedissonClient redissonClient1 = Redisson.create(config1);
 
        Config config2 = new Config();
        config2.useSingleServer().setAddress("redis://192.168.200.150:7001").setDatabase(0);
        RedissonClient redissonClient2 = Redisson.create(config2);
 
        Config config3 = new Config();
        config3.useSingleServer().setAddress("redis://192.168.200.150:7002").setDatabase(0);
        RedissonClient redissonClient3 = Redisson.create(config3);
 
        Config config4 = new Config();
        config4.useSingleServer().setAddress("redis://192.168.200.150:7003").setDatabase(0);
        RedissonClient redissonClient4 = Redisson.create(config4);
 
        Config config5 = new Config();
        config5.useSingleServer().setAddress("redis://192.168.200.150:7004").setDatabase(0);
        RedissonClient redissonClient5 = Redisson.create(config5);
 
        RLock rLock1 = redissonClient1.getLock(lockKey);
        RLock rLock2 = redissonClient2.getLock(lockKey);
        RLock rLock3 = redissonClient3.getLock(lockKey);
        RLock rLock4 = redissonClient4.getLock(lockKey);
        RLock rLock5 = redissonClient5.getLock(lockKey);
 
        RedissonRedLock redissonRedLock = new RedissonRedLock(rLock1,rLock2,rLock3,rLock4,rLock5);
 
        return redissonRedLock;
    }
}
```

+ RedLock

```java
package com.itheima.lock.redisson;
 
import org.redisson.RedissonRedLock;
import org.redisson.api.RLock;
import org.redisson.api.RedissonClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
 
import java.util.concurrent.TimeUnit;
 
 
@Component
public class RedLock {
 
    @Autowired
    private RedissonClient redissonClient01;
    private RedissonClient redissonClient02;
    private RedissonClient redissonClient03;
    private RedissonClient redissonClient04;
    private RedissonClient redissonClient05;
 
    /***
     * 加锁,会一直循环加锁，直到拿到锁
     * @param lockKey
     * @return
     */
    public RedissonRedLock lock(String lockKey) {
        RLock rLock1 = redissonClient01.getLock(lockKey);
        RLock rLock2 = redissonClient02.getLock(lockKey);
        RLock rLock3 = redissonClient03.getLock(lockKey);
        RLock rLock4 = redissonClient04.getLock(lockKey);
        RLock rLock5 = redissonClient05.getLock(lockKey);
        RedissonRedLock redissonRedLock = new RedissonRedLock(rLock1,rLock2,rLock3,rLock4,rLock5);
        return redissonRedLock;
    }
 
}
 
```

 

### 3.4 Redis与zookeeper分布式锁对比

​    redis实现分布式锁优点在于其性能很高，能够支撑高并发的加锁与解锁操作。而其缺点也很明显，主要如下：

- 采用抢占式方式进行锁的获取，需要不断的在用户态进行CAS尝试获取锁，对CPU占用率高。

- redis本身并不是CP模型，即便采用了redlock算法，但仍然无法保证百分百不会出现问题，如持久化问题。

  对于redis分布式锁的使用，在企业中是非常常见的，绝大多数情况不会出现极端情况。

 

​    zookeeper实现分布式的优点在于其是强一致性的，采用排队监听的方式获取锁，不会像redis那样不断进行轮询尝试，对性能消耗较小。其缺点则是如果频繁的加锁和解锁，对zk服务器压力较大。

​    当进行技术选型时，应该对其优缺点结合公司当前情况进行考虑。 如果公司有条件使用zk集群，更推荐使用zk的分布式锁，因为redis实现分布式锁有可能出现数据不正确的情况，但如果公司没有zk集群，使用redis集群完成分布式锁也无可厚非。

 