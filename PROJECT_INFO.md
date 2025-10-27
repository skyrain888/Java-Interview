# Java-Interview 项目信息

## 项目概述

Java-Interview 是一个全面的 Java 知识点和面试题库项目，涵盖了 Java 基础知识、底层原理、算法详解以及上层应用设计等内容。项目内容包含大量大厂面试真题，适合 Java 开发者系统学习和面试准备。

**作者**: crossoverJie
**联系方式**: crossoverJie#gmail.com
**QQ交流群**: 787381170

## 项目统计

- **文档数量**: 30+ 篇技术文档
- **代码示例**: 61 个 Java 示例程序
- **涵盖主题**: 11 个主要技术领域
- **构建状态**: [![Build Status](https://travis-ci.org/crossoverJie/Java-Interview.svg?branch=master)](https://travis-ci.org/crossoverJie/Java-Interview)

## 技术栈

### 核心技术

- **Java 版本**: JDK 1.8
- **构建工具**: Maven
- **框架**: Spring Boot 1.5.6.RELEASE
- **主要依赖**:
  - Spring AOP
  - Guava 19.0
  - FastJSON 1.1.40
  - Apache Commons Lang3 3.4
  - CGLIB 3.2.5
  - Log4j 1.2.17

### 开发环境

- 编码格式: UTF-8
- Maven 编译器插件版本: 2.3.2
- 持续集成: Travis CI

## 项目结构

```
Java-Interview/
├── .github/              # GitHub 配置文件
├── .travis.yml          # Travis CI 配置
├── MD/                  # 技术文档目录
│   ├── collection/      # 集合框架相关文档
│   ├── concurrent/      # 并发编程相关文档
│   └── spring/          # Spring 框架相关文档
├── src/
│   ├── main/java/       # 主要源代码
│   │   └── com/crossoverjie/
│   │       ├── actual/          # 实际问题示例
│   │       ├── algorithm/       # 算法实现
│   │       ├── basic/           # Java 基础
│   │       ├── classloader/     # 类加载器示例
│   │       ├── concurrent/      # 并发示例
│   │       ├── design/          # 设计模式
│   │       ├── gc/              # 垃圾回收示例
│   │       ├── guava/           # Guava 使用示例
│   │       ├── oom/             # OOM 相关示例
│   │       ├── proxy/           # 代理模式（JDK/CGLIB）
│   │       ├── red/             # 红包算法
│   │       ├── spring/          # Spring 相关示例
│   │       └── synchronize/     # 同步机制
│   └── test/java/       # 测试代码
├── pom.xml              # Maven 项目配置
└── README.md            # 项目说明文档
```

## 知识体系分类

### 1. 常用集合
- ArrayList/Vector 实现原理
- LinkedList 源码分析
- HashMap 底层实现
- HashSet 原理解析
- LinkedHashMap 实现机制

### 2. Java 多线程
- 多线程常见问题
- synchronize 关键字原理
- 多线程三大核心（原子性、可见性、有序性）
- Java 锁机制详解
- ReentrantLock 实现原理
- ConcurrentHashMap 实现原理
- 线程池原理与使用
- 线程间通信机制
- volatile 关键字深入理解

### 3. JVM 相关
- Java 运行时内存划分
- 类加载机制详解
- OOM 问题分析
- 垃圾回收机制
- 对象创建与内存分配

### 4. 分布式系统
- 分布式限流方案
- 基于 Redis 的分布式锁
- 分布式缓存设计
- 分布式 ID 生成器

### 5. 常用框架
- Spring Bean 生命周期
- Spring AOP 实现原理
- Guava Cache 源码分析
- SpringBoot 启动过程
- Tomcat 类加载机制

### 6. 架构设计
- 秒杀系统设计
- 秒杀架构实践

### 7. 数据库
- MySQL 索引原理
- SQL 优化技巧
- 数据库水平/垂直拆分

### 8. 数据结构与算法
- 红包算法实现
- 二叉树中序遍历
- 快乐数字判断
- 链表环检测
- Two Sum 问题
- 一致性 Hash 算法
- 限流算法
- 链表反转
- 合并有序链表
- 两个栈实现队列
- LRU Cache 实现

### 9. Netty 相关
- SpringBoot 整合长连接心跳机制

### 10. 网络协议
- TCP/IP 协议详解

### 11. 面试经验
- 大厂面试经验分享

## 代码示例模块

### 算法实现
- `RedPacket.java` - 红包算法
- `BinaryNode.java` - 二叉树操作
- `HappyNum.java` - 快乐数字
- `LinkLoop.java` - 链表环检测
- `TwoSum.java` - Two Sum 问题
- `ReverseNode.java` - 链表反转
- `MergeTwoSortedLists.java` - 合并有序链表
- `TwoStackQueue.java` - 栈实现队列

### 设计模式
- 工厂方法模式实现
- JDK 动态代理
- CGLIB 动态代理

### Spring 示例
- Bean 生命周期演示
- Spring AOP 示例
- Spring Aware 接口使用

### 并发编程
- 同步机制示例
- 线程通信实现
- 交替打印奇偶数

### JVM 相关
- GC 演示示例
- OOM 场景模拟
- 类加载器示例

## 快速开始

### 环境要求
- JDK 1.8+
- Maven 3.x

### 构建项目

```bash
# 克隆项目
git clone https://github.com/crossoverJie/Java-Interview.git

# 进入项目目录
cd Java-Interview

# 编译项目
mvn clean compile

# 运行测试
mvn test

# 打包项目
mvn clean package
```

### 运行示例代码

项目中的示例代码都可以直接运行，例如：

```bash
# 运行具体的算法示例
mvn exec:java -Dexec.mainClass="com.crossoverjie.algorithm.TwoSum"
```

## 文档阅读指南

1. **初学者**: 建议从"常用集合"和"Java 多线程"开始学习
2. **进阶学习**: 深入学习 JVM、分布式系统相关内容
3. **面试准备**: 重点关注算法实现和各个主题的原理分析
4. **实战参考**: 查看架构设计部分的秒杀系统设计

## 如何贡献

如果这个项目对你有帮助，请点个 Star 支持一下！

- 发现问题或有疑问：[提交 Issue](https://github.com/crossoverJie/Java-Interview/issues)
- 有好的想法或改进：[提交 Pull Request](https://github.com/crossoverJie/Java-Interview/pulls)

## 学习建议

1. **系统学习**: 按照知识体系分类，从基础到进阶逐步学习
2. **理论+实践**: 阅读文档的同时，运行和调试相关代码示例
3. **深入源码**: 结合文档分析，深入理解 JDK 和框架源码
4. **总结归纳**: 将知识点整理成自己的笔记体系
5. **持续更新**: 关注项目更新，学习新增的知识点

## 相关链接

- **GitHub 仓库**: https://github.com/crossoverJie/Java-Interview
- **作者博客**: http://crossoverjie.top
- **Travis CI**: https://travis-ci.org/crossoverJie/Java-Interview

## 许可证

本项目采用 LICENSE 许可证，详见项目根目录的 LICENSE 文件。

---

**最后更新**: 2025-10-27
**项目状态**: 持续更新中

如有任何问题或建议，欢迎通过以下方式联系：
- 邮箱: crossoverJie#gmail.com
- QQ群: 787381170
