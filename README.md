# 在线小说阅读平台

[99源码网 · 项目介绍与原系统资料](https://ym.maptoface.com/archives/56540)

读者可以按分类找书、进入详情和章节、查看阅读历史。管理端维护书目、分类、章节和展示内容。

## 原系统运行截图

图片来自原项目的运行记录。公开仓库只提供空表结构，初始化后不会自动出现图中的业务数据。

**图 1　阅读首页与推荐书目**

![阅读首页与推荐书目](docs/1.jpg)

**图 2　分类书架**

![分类书架](docs/2.jpg)

**图 3　作品详情与章节入口**

![作品详情与章节入口](docs/3.jpg)

**图 4　后台书目维护**

![后台书目维护](docs/4.jpg)

## 架构与源码导航

| 源码路径 | 阅读重点 |
| --- | --- |
| [NovelApplication](src/main/java/com/wfuhui/NovelApplication.java) | 服务启动与组件扫描 |
| [ApiBookController](src/main/java/com/wfuhui/modules/book/api/ApiBookController.java) | 用户端接口的请求参数和返回值 |
| [页面模板](src/main/resources/views/index.html) | 对照页面操作与接口请求 |
| [数据源配置](src/main/resources/application-dev.yml) | 数据库名、端口与本地文件路径 |

### 关键数据关系

`book_category` 与 `book_book` 管理分类和作品，章节数据在 `book_chapter`，阅读记录与评价分别在 `book_history` 和 `book_evaluation`。

## 在本地运行

建议使用 JDK 8、Maven 3 和 MySQL 5.7。请在隔离开发环境中运行。

### 1. 准备数据库

在 MySQL 客户端中使用独立的测试库，先将 SOURCE 后的路径替换为 [schema.sql](schema.sql) 的绝对路径。脚本共定义 9 张表。

~~~sql
CREATE DATABASE zxz CHARACTER SET utf8mb4;
USE zxz;
SOURCE D:/demo/novel-bookshelf-boot/schema.sql;
SHOW TABLES;
~~~

### 2. 配置与启动

在项目根目录导入 pom.xml。设置本地环境变量 `DB_USERNAME` 和 `DB_PASSWORD`，并核对数据源地址。

默认使用 dev 配置。为 `JWT_SECRET` 设置独立的本地随机密钥。微信相关参数由 [application.yml](src/main/resources/application.yml) 中的 WX 系列环境变量提供，未设置时相关服务不可用。上传目录指向本地 local-data 目录。

在已设置环境变量的终端执行以下命令，或直接运行 `com.wfuhui.NovelApplication`。

~~~sh
mvn spring-boot:run
~~~

### 3. 验证入口与排错

访问 `http://localhost:10001/`。未预置账号，请按照登录逻辑初始化本地 `sys_user` 记录。如果端口已被占用，修改服务端口后请同步修改前端请求和文件服务地址。服务端未附带上传文件和第三方凭据。

### 4. 业务验证建议

创建一本虚构作品并添加两个自写短章节。验证目录顺序、章节切换和历史记录。不提供原站小说正文或用户数据。

## 适用范围

已核对源码入口、数据库表名和配图路径。以上为本地复现步骤，未完成整套系统的编译、数据库导入与联机测试。旧依赖及原有权限逻辑需要进一步审查，仅建议在隔离环境学习。请使用虚构数据，不要开放公网访问。

## 许可

自有代码使用 [MIT](LICENSE)。保留原作者注释，第三方库、界面组件与素材按各自许可使用。
