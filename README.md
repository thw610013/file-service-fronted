## Nginx功能实现

1. **静态资源服务器**：直接提供图片文件访问服务，避免Java应用处理静态资源，提高性能
2. **SSL终端**：处理HTTPS请求，提供安全的图片访问
3. **反向代理**：将API请求代理到后端Java应用
4. **防盗链保护**：通过referer检查防止图片盗用
5. **缓存优化**：为图片和静态资源设置合适的缓存策略
6. **前端页面服务**：提供React前端页面（可选）

---

### Nginx 的Docker构建和启动命令（分为两种）

- 不部署前端服务（Https 版本）

 1. 将Dockerfile_simple 中的内容替换到 Dockerfile 中 。
 2. 将nginx_simple.conf 替换到 nginx.conf 中。
 3. 上传 Dockefile 、nginx.conf 、referers.conf 到服务器合适目录下。（注意：referers.conf 文件需要放在服务器的nginx.conf 所指定的目录下（如/etc/nginx/conf）
 4. 修改 referers.conf 文件，将允许访问的 ip 地址替换为实际需要访问的 ip 地址。
 5. 执行 
 ```bash
docker build -t file-service-nginx:latest .
```
6. 启动容器：
```bash
docker run -d -p 80:80 -p 443:443 \
-v ~/uploads:/usr/share/nginx/html/files \
-v /etc/nginx/conf/referers.conf:/etc/nginx/conf/referers.conf \
--name react-app file-service-nginx
```
---

- 部署前端服务（Https 版本）
1. 运行npm build 生成静态文件
```bash
npm run build
```
2. 将 Dockerfile 、 nginx.conf 、 dist 、 referers.conf 上传到服务器。（referers.conf 放在nginx.conf 所指定的目录下）

3. 修改 referers.conf 文件，将允许访问的 ip 地址替换为实际需要访问的 ip 地址。

4. 构建镜像：
```bash
docker build -t file-service-nginx:latest .
```
5. 运行容器：
```bash
docker run -d -p 80:80 -p 443:443 \
-v ~/uploads:/usr/share/nginx/html/files \
-v /etc/nginx/conf/referers.conf:/etc/nginx/conf/referers.conf \
--name react-app file-service-nginx
```

---

### React项目说明

需要注意的是，React前端项目并不是必须的。它的主要作用是提供一个手动上传图片的界面，方便测试和使用图片上传功能。

在实际生产环境中，您可以只启动Nginx来提供图片访问服务，而通过其他方式（如移动端App、后端服务等）上传图片。这种架构的优势在于：

1. **性能优化**：Nginx处理静态资源比Java应用更高效
2. **解耦设计**：图片存储和访问服务与前端界面分离
3. **灵活部署**：可以根据需要选择是否部署前端界面
4. **资源节约**：不需要前端界面时可以节省资源
