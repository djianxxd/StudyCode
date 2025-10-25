# Java 编程基础教程 - 第1部分：基础介绍

## 1. Java简介与环境搭建

Java是一种广泛使用的面向对象编程语言，具有"一次编写，到处运行"的特性。

### 安装JDK (Java Development Kit)

1. 访问Oracle官网下载最新版JDK
2. 安装JDK并设置环境变量
   - 设置JAVA_HOME: 指向JDK安装目录
   - 将%JAVA_HOME%\bin添加到PATH环境变量

### 验证安装

打开命令提示符，输入以下命令验证Java安装：

```bash
java -version
javac -version
```

## 2. 第一个Java程序

创建一个名为`HelloWorld.java`的文件：

```java
/**
 * 这是一个简单的Java程序示例
 * 每个Java程序都必须有一个类，类名必须与文件名相同
 */
public class HelloWorld {
    // main方法是程序的入口点
    public static void main(String[] args) {
        // 使用System.out.println()方法输出文本到控制台
        System.out.println("Hello, World!");
        
        // 也可以使用System.out.print()方法（不换行）
        System.out.print("Welcome to ");
        System.out.println("Java Programming!");
        
        // 使用注释来解释代码
        // 这是单行注释
        
        /*
         * 这是多行注释
         * 可以跨越多行
         */
        
        /**
         * 这是文档注释
         * 用于生成JavaDoc文档
         */
    }
}
```

### 编译和运行

```bash
# 编译Java源文件
javac HelloWorld.java

# 运行编译后的类文件
java HelloWorld
```

## 3. Java程序结构

Java程序的基本结构包括：

1. **包声明** - 可选，用于组织类
   ```java
   package com.example.myapp;
   ```

2. **导入语句** - 可选，用于导入其他包中的类
   ```java
   import java.util.Scanner;
   import java.util.*;  // 导入整个包
   ```

3. **类定义** - 必需，每个Java程序至少有一个类
   ```java
   public class MyClass {
       // 类的内容
   }
   ```

4. **主方法** - 程序的入口点
   ```java
   public static void main(String[] args) {
       // 方法的内容
   }
   ```

## 4. Java命名规范

Java使用驼峰命名法，遵循以下规范：

1. **类名** - 首字母大写的名词，如`Student`、`Person`、`BankAccount`
2. **接口名** - 首字母大写，通常是形容词，如`Runnable`、`Serializable`
3. **方法名** - 首字母小写的动词，如`getName()`、`calculateTotal()`
4. **变量名** - 首字母小写的名词，如`firstName`、`accountBalance`
5. **常量名** - 全部大写，单词间用下划线分隔，如`MAX_VALUE`、`PI`
6. **包名** - 全部小写，通常使用组织的反向域名，如`com.company.project`

## 5. Java代码风格

良好的代码风格使代码更易读、易维护：

1. **缩进** - 使用4个空格或1个制表符
2. **大括号** - 开始大括号与声明在同一行，结束大括号单独一行
   ```java
   if (condition) {
       // 代码块
   }
   ```
3. **行长度** - 通常不超过80-120个字符
4. **注释** - 使用适当的注释解释复杂的逻辑
5. **空行** - 使用空行分隔逻辑相关的代码块
6. **导入语句** - 避免使用通配符导入（如`import java.util.*`）

## 6. Java文档注释

Java支持特殊的文档注释，可以使用JavaDoc工具生成HTML文档：

```java
/**
 * 这个类表示一个学生
 * 
 * @author 张三
 * @version 1.0
 * @since 2023-01-01
 */
public class Student {
    /**
     * 学生的姓名
     */
    private String name;
    
    /**
     * 获取学生姓名
     * 
     * @return 学生的姓名
     */
    public String getName() {
        return name;
    }
    
    /**
     * 设置学生姓名
     * 
     * @param name 要设置的姓名
     * @throws IllegalArgumentException 如果姓名为null或空
     */
    public void setName(String name) {
        if (name == null || name.isEmpty()) {
            throw new IllegalArgumentException("姓名不能为空");
        }
        this.name = name;
    }
}
```

## 7. Java编码规范

遵循标准的Java编码规范可以提高代码质量：

1. 每个源文件只包含一个公共类
2. 源文件名与公共类名相同
3. 避免使用魔法数字，使用命名常量代替
4. 方法应该简短且专注于单一功能
5. 变量声明应尽可能靠近其使用位置
6. 避免过深的嵌套（if-else、循环等）
7. 使用有意义的变量和方法名
8. 适当处理异常，不要忽略异常
9. 避免过度注释，代码本身应该是自解释的
10. 使用适当的访问修饰符（private、protected、public）

## 8. 常见的Java开发工具

1. **Eclipse** - 免费的集成开发环境(IDE)
2. **IntelliJ IDEA** - JetBrains开发的强大IDE（有社区版和商业版）
3. **NetBeans** - 另一个流行的免费IDE
4. **Visual Studio Code** - 轻量级编辑器，通过插件支持Java开发
5. **Maven/Gradle** - 项目构建和依赖管理工具
6. **JUnit** - 单元测试框架
7. **Git** - 版本控制系统

## 9. Java学习路线建议

1. 掌握Java基础语法和面向对象编程概念
2. 学习Java标准库（集合、IO、多线程等）
3. 了解Java虚拟机(JVM)基础知识
4. 学习常用设计模式
5. 掌握数据库访问技术（JDBC、JPA等）
6. 学习Web开发框架（Spring、Spring Boot等）
7. 了解微服务架构和云原生开发
8. 学习性能优化和调试技巧