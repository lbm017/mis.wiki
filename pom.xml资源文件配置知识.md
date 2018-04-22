构建Maven项目的时候，如果没有进行特殊的配置，Maven会按照标准的目录结构查找和处理各种类型文件。

src/main/java
这个目录中的所有*.java文件编译到target/classes目录中，其他非*.java文件都会被忽略掉。

src/main/resouces
这个目录中的文件会被复制到target/classes

有时候有些配置文件通常与.java文件一起放在src/main/java目录（如mybatis映射文件）。有的时候还希望把其他目录中的资源也复制到classes目录中。这些情况下就需要在Pom.xml文件中，如：

`<resource>
<directory>src/main/java</directory>
<includes>
<include>**/*.xml</include>
</includes>
</resource>`

注意：如果resouces目录下有xml文件，下面代码不要再pom.xml中配置，会出现错误
`<resource>
<directory>src/main/resouces</directory>
<includes>
<include>**/*.xml</include>
</includes>
</resource>`
     