在 CentOS 7 系统上部署 Spring Boot 和 Vue.js 应用程序的一般步骤如下：

### 先决条件：

1. 确保 CentOS 7 已安装，且 yum 和系统已更新。
2. 安装 JDK（Java Development Kit）。
3. 安装 Tomcat。
4. 确保你的 Spring Boot 应用程序可以打包为可执行的 JAR 文件。
5. 确保你的 Vue.js 应用程序可以打包为静态文件。

### 安装 JDK

```bash
sudo yum install java-1.8.0-openjdk-devel
```

### 安装 Tomcat

1. **下载 Tomcat**：

   ```bash
   cd /opt
   sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.70/bin/apache-tomcat-9.0.70.tar.gz
   ```

2. **解压缩**：

   ```bash
   sudo tar xzf apache-tomcat-9.0.70.tar.gz
   sudo mv apache-tomcat-9.0.70 tomcat
   ```

3. **为 Tomcat 设置权限**：

   ```bash
   sudo chown -R $(whoami) tomcat
   ```

4. **启动 Tomcat**：

   ```bash
   cd tomcat/bin
   ./startup.sh
   ```

   然后在浏览器中访问 `http://<your-server-ip>:8080`，确认 Tomcat 是否启动成功。

### 部署 Spring Boot 应用程序

1. **打包 Spring Boot 应用**：

   在 Spring Boot 项目目录下运行：

   ```bash
   mvn clean package
   ```

   这会生成一个位于 `target` 目录下的 JAR 文件。

2. **移动 JAR 文件**：

   将生成的 JAR 文件移动到 Tomcat 的 `webapps` 目录下：

   ```bash
   cp target/your-spring-boot-app.jar /opt/tomcat/webapps/
   ```

3. **在 Tomcat 中配置 Spring Boot**：

   在 `webapps` 下创建 `your-spring-boot-app` 目录，并将 JAR 文件改名为 `ROOT.war`，这样 Spring Boot 应用就会在访问 `http://<your-server-ip>:8080/` 时运行：

   ```bash
   mkdir /opt/tomcat/webapps/your-spring-boot-app
   mv /opt/tomcat/webapps/your-spring-boot-app.jar /opt/tomcat/webapps/your-spring-boot-app/ROOT.war
   ```

4. **重启 Tomcat**：

   ```bash
   cd /opt/tomcat/bin
   ./shutdown.sh
   ./startup.sh
   ```

### 部署 Vue.js 应用程序

1. **打包 Vue.js 应用**：

   在 Vue.js 项目目录下运行：

   ```bash
   npm run build
   ```

   这会生成一个 `dist` 目录，里面包含了静态文件。

2. **复制静态文件到 Tomcat**：

   将 `dist` 目录的内容复制到 Tomcat 的 `webapps/ROOT` 目录下：

   ```bash
   cp -r dist/* /opt/tomcat/webapps/ROOT/
   ```

3. **重启 Tomcat** 以确保应用正常运行：

   ```bash
   cd /opt/tomcat/bin
   ./shutdown.sh
   ./startup.sh
   ```

### 访问应用

1. **访问 Vue.js 应用**：

   在浏览器中访问 `http://<your-server-ip>:8080/` 你应该能看到 Vue.js 应用。

2. **访问 Spring Boot API**：

   如果你的 Spring Boot 应用有 REST API，可以通过类似 `http://<your-server-ip>:8080/api/...` 的 URL 访问。

### 常见问题排查

- 如果 Tomcat 启动失败，请检查 `logs/catalina.out` 文件以获取详细的错误信息。
- 确保防火墙允许访问 8080 端口。

使用以上步骤，你应该能够在 CentOS 7 上成功部署 Spring Boot 和 Vue.js 应用程序。如果你有其他问题，请随时询问！