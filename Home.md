Welcome to the archguard.org wiki!

## Current Diagram

![future](http://www.plantuml.com/plantuml/png/bLHVJnj747_tfzZw2QI6Qr2V-XGRcnH2KZScpsYxjp5NrhkdlJseMrLAmfy08ZhID9LA6veea5IjIf3IaXHClqozT-R9Nw5pVyvmbvWcVl7CxCplzvlPsxdaA2oLssI53onEc6jILp8qgvJjV68O4Y-CD2mrwtxXEbGImHNbQeI8fd7T8bYQuff5RSgCiOylr1ZcwiRLAKDIHh53ZOiNFeBup1WKOOjJEMA7B8KQbOxWCzMlr528UV53L2n9CcifIbGH77_xmDzUqgzNaO4IUtsxE9ol6uNK2fqFAtJxblRkGqgXtd8KRSwKXSjDB5j394M_x89OD2OaBGwZRme8VdrTGqIOjCGnQpcMCrw5YZ48e3I2nergCGDpOmAu1aDS5QRBQ1ucXBWY5BFucIPNL_pjJRt-ItVnkDVUqC_kTFvvrFthXpZ-xwtR_iPT__7Ts1tItc_T5qULyl1RsUi4Sx1JsiJDikhDfU3mkR_sk-zvtVt5uFjVzVAkzfxssgi0hbT-h9H1HkVrFU3fjTS6yamBmHnqbWfDOkdao9PVTOuVn6JwrIwuaACtbdljhKayZvDEbry6Bu-WqzfK_VEfL5CIwnmz3HxVrZlt_4TtzE4pY4nY8eZmrtVr_NLmBrlAzpOxXplTlNrz_33OMehfphsUacbQoX8ybP_wMVL0sVtp-Sc3Gv3RVR7KQU_tMIEferSKc7fdw-J9ty5FUy7Uas1p9VXZ3KPPASFuO9Zf14zbV4dvdCKTW9-CBJJHn0qQybK4cGklgwZtjlJgGN9-yl1dlUZbK4ngKsvIJbfHIrzJMMDkm-8XIly8fMSeFWmvmh4NJybzxxlEqG60dqBVPAq5tAfJEMyH2fdZaO-IG5XRTsrRI8KgPLHobK2ktP3Of7c9WhXDobN9jaDLYOV0ZJ0MSAC1oXo0XR-RGYBC62eRLLIgJUIWg2lf7Av7gL1RFUFsUyh7Xn7AO61uketmwS9yc6WbZpcAe3WKoPgbZ8L6748EaPQj8h1l2_2xJbcwiTxO6B0ZO2r4WkgVNOCMqkJHzqn-unF9PaQfUS2tBfzFfwThEOfyNNPjl6D1_XaDhkn3PzP6T6VHrKtmUJ57qwO6VzN_LtvUzRiFfp_uSvvNR6J8Bq6kssJ_0G00)

### 说明（目标）

* code-scanner 只写
* code-analysis读数据分析（一级，二级都有）- 但现在report里面的dashboard部分也会写
* code-addition杂货铺，一个月整理一次，孵化出新的服务（服务体量>1000行）
   * systemInfo删除时候会清楚相关DB table，所以如果后续添加了表，需要在那里维护一下


## Env Info

* Env:
   * Dev：https://ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn:10443/
   * Prod：https://ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn:11443/
* DB:
   * Dev: jdbc:mysql://ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn:13306/default@default
   * Prod: jdbc:mysql://ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn:13308/default@default
* Swagger: http://ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn:18079/swagger-ui/index.html
* Grafana: http://ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn:3000/d/UGYmetHMk/module-and-package-and-class-metrics?orgId=1
* Jenkins: http://ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn:8080/
如果硬盘满，可以尝试
   ```
   ssh -i ArchGuardKey.pem ec2-user@ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn
   docker system prune
   ```

### Port Mapping

| Service                | Dev Port                   | Prod Port                  |
|------------------------|----------------------------|----------------------------|
| dependence_visual      | - "10080:80" - "10443:443" | - "11080:80" - "11443:443" |
| code-analysis-addition | - "18080:8080"             | - "18180:8080"             |
| code-analysis-module   | - "18083:8080"             | - "18183:8080"             |
| code-scanner           | - "18082:8080"             | - "18182:8080"             |
| eureka-server          | - "8761:8761"              |                            |
| document-app           | - "18079:8080"             |                            |
| mysql                  | - "13306:3306"             | - "13308:3306"             |
| influxdb               | - '8086:8086'              | - '8186:8086'              |
| grafana                | - '3000:3000'              | - '3100:3000'              |


## Q & A

### 如何手动更新数据而绕过代码扫描

需要首先登录到服务器， 然后：
```
cd /home/ec2-user/Dubbo
curl -sSL http://ec2-68-79-38-105.cn-northwest-1.compute.amazonaws.com.cn:8080/job/code-scanners/lastSuccessfulBuild/artifact/scan_java_bytecode/target/scan_java_bytecode-1.X-jar-with-dependencies.jar -o scan_java_bytecode-1.X-jar-with-dependencies.jar
java -Ddburl="jdbc:mysql://root:prisma@localhost:13306/default@default?useSSL=false" -jar scan_java_bytecode-1.X-jar-with-dependencies.jar /home/ec2-user/Dubbo/dubbo-samples -parse-xml
```
