# Eclipse导入spring-boot-plus

## 安装lombok插件

#### ！！！请先确保Eclipse已安装lombok插件！！！
### 👉 [下载lombok](https://www.projectlombok.org/downloads/lombok.jar)
### 运行lombok进行安装
- 例如lombok下载到：C:\Users\Admin\Downloads
- Win + R 打开命令行

> 进入到Downloads目录
```bash
cd C:\Users\Admin\Downloads
```

> 执行lombok.jar或者双击
```bash
java -jar lombok.jar
```

### 选择eclipse目录，进行安装
![选择eclipse目录，进行安装](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9zcHJpbmctYm9vdC1wbHVzLmdpdGVlLmlvL2RvY3MvZWNsaXBzZS9sb21ib2staW5zdGFsbC5wbmc)

> 安装成功提示

![安装成功提示](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9zcHJpbmctYm9vdC1wbHVzLmdpdGVlLmlvL2RvY3MvZWNsaXBzZS9sb21ib2staW5zdGFsbC1zdWNjZXNzLnBuZw)

> 查看eclipse目录是否有lombok.jar

![查看eclipse目录是否有lombok.jar](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9zcHJpbmctYm9vdC1wbHVzLmdpdGVlLmlvL2RvY3MvZWNsaXBzZS9sb21ib2stZWNsaXBzZS1kaXIucG5n)

> 查看eclipse.ini或者SpringToolSuite4.ini中最后一行是有有以下配置
```text
-javaagent:C:\Users\Admin\Downloads\sts-4.3.1.RELEASE\lombok.jar
```

### 重启eclipse，刷新项目，完成
- 如果以上步骤都已成功，说明lombok安装成功！
- 重启eclipse！
- 此时项目中的log.info能正常使用
- 如果还是报错，F5刷新以下项目


## Eclipse导入maven项目

> 导入已存在的maven项目

![导入已存在的maven项目](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9zcHJpbmctYm9vdC1wbHVzLmdpdGVlLmlvL2RvY3MvZWNsaXBzZS9pbXBvcnQtbWF2ZW4ucG5n)

> 选择项目目录

![选择项目目录](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9zcHJpbmctYm9vdC1wbHVzLmdpdGVlLmlvL2RvY3MvZWNsaXBzZS9pbXBvcnQtbWF2ZW4tMS5wbmc)

> eclipse项目目录结构

![eclipse项目目录结构](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9zcHJpbmctYm9vdC1wbHVzLmdpdGVlLmlvL2RvY3MvZWNsaXBzZS9wcm9qZWN0LWRpci5wbmc)
- 导入项目后，先更新maven
- 右键项目--> Maven --> Update Project
- 或者Alt+F5
- 此时会下载依赖，稍等一会...

### 启动项目
- 项目没有报错，启动项目

![项目启动入口类](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9zcHJpbmctYm9vdC1wbHVzLmdpdGVlLmlvL2RvY3MvZWNsaXBzZS9lY2xpcHNlLW1haW4tY2xhc3MucG5n)

- 右键Run As --> Spring Boot APP

### Eclipse启动日志

![eclipse启动日志](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9zcHJpbmctYm9vdC1wbHVzLmdpdGVlLmlvL2RvY3MvZWNsaXBzZS9lY2xpcHNlLXByb2plY3Qtc3VjY2Vzcy5wbmc)

#### 图中红框出，是项目信息
- projectFinalName：项目名称
- projectVersion：项目版本
- profileActive：当前maven profile激活环境
- 例如`local`，对应配置文件`application-local.yml`配置
- contextPath：项目访问根路径
- port：项目端口
- home：项目主界面，Spring Boot Admin监控界面
- docs：swagger接口界面

### 访问Spring Boot Admin
> 👉 [http://localhost:8888](http://localhost:8888/docs)

- spring-boot-plus主界面，Spring Boot Admin

![Spring Boot Admin](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9nZWVraWRlYS5vc3MtY24tY2hlbmdkdS5hbGl5dW5jcy5jb20vc3ByaW5nLWJvb3QtcGx1cy9pbWcvc3ByaW5nYm9vdGFkbWluL3NwcmluZ2Jvb3RhZG1pbi1ob21lLnBuZw)

### 访问Swagger
> 👉 [http://localhost:8888/swagger-ui.html](http://localhost:8888/swagger-ui.html)

- Swagger界面

![swagger](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9nZWVraWRlYS5vc3MtY24tY2hlbmdkdS5hbGl5dW5jcy5jb20vc3ByaW5nLWJvb3QtcGx1cy9pbWcvc3lzLWxvZy1zd2FnZ2VyLnBuZw)