### 欢迎查阅hsweb-expands的使用指南!
#### 说明
#### 1.首先把项目down下来
`git clone https://github.com/hs-web/hsweb-expands.git`
#### 2.然后运行mvn install时跳过Test
`mvn install -DskipTests`
使用 mvn package -DskipTests 跳过单元测试，但是会继续编译；如果没时间修改单元测试的bug，或者单元测试编译错误。
#### 或者（推荐）
`mvn install -Dmaven.test.skip=true`
#### 使用maven.test.skip，不但跳过单元测试的运行，也跳过测试代码的编译。
#### 也可以修改pom文件
`<project>  
  [...]  
  <build>  
    <plugins>  
      <plugin>  
        <groupId>org.apache.maven.plugins</groupId>  
        <artifactId>maven-surefire-plugin</artifactId>  
        <version>2.18.1</version>  
        <configuration>  
          <skipTests>true</skipTests>  
        </configuration>  
      </plugin>  
    </plugins>  
  </build>  
  [...]  
</project>`
#### 3.BUILD SUCCESS后打开单元测试用例。找到你需要的功能点，运行测试。
#### 4.进入相关方法查看理解源码。
