# 中间件常用命令与最小实践指南

> **全局协议**：本文件执行 SKILL.md 中定义的「通用学生类型处理协议」和「讲解方向切换协议」。每个阶段末尾触发自大型验证检测。

本文件为阶段5（常用命令与最小实践）提供通用指导，适用于**任意类型的中间件**。接到具体中间件教学任务后，先判断该中间件的核心功能模式，再据此选取命令与设计 Demo。

**急躁型跳转**：如果学生要求跳过 → 先确认服务正在运行（一条验证命令）→ 直接跳到「五、完整可运行 Demo 示例」→ 实践完成后问"想了解命令背后的原理吗？"

## 一、功能模式判定

将目标中间件归入以下一种模式（以最主要的一种为准），然后进入对应 Demo 路径：

| 模式 | 核心交互特征 | 典型中间件 | Demo 方向 | 第一条命令（推荐默认） |
|:---|:---|:---|:---|:---|
| **数据存取型** | 写入→读出 | Redis, etcd | SET → GET → EXISTS → DEL | `SET key value` |
| **消息/事件流型** | 生产→消费 | Kafka, RabbitMQ, Pulsar | 创建主题→生产→消费→查偏移 | `kafka-topics.sh --create --topic test` |
| **配置驱动型** | 改配置→重载→验证 | Nginx, HAProxy | 验语法→改配置→重载→curl 验证 | `nginx -t` |
| **存储/文件型** | 上传→下载→列出 | MinIO, HDFS | 建桶→上传→列表→下载→删除 | `mc mb myminio/demo` |
| **协调/注册发现型** | 创建节点→读写→监听 | ZooKeeper, etcd, Consul | create→get→stat→ls→delete | `create /demo "hello"` |
| **计算/处理型** | 提交作业→查状态→取结果 | Flink, Spark | 提交→查状态→看Dashboard→取消 | `flink run -d job.jar` |

**混合情形**：若某中间件同时涉及多个模式（如 etcd 兼具数据存取和协调），优先按最典型的定位选取——etcd 以协调型为主，数据存取是底层手段。

## 二、命令选取

按以下优先级筛选，总数不超过 5 个：

1. **核心操作（1-2 个）**：体现该中间件最关键的动作（写+读）
2. **辅助验证（1-2 个）**：证明核心操作生效了（查看数据/状态）
3. **资源管理（按需，1 个）**：创建或删除测试资源

**避免选取**：性能调优类命令、危险操作（强制删除、清空）、冷僻调试命令。

## 三、命令讲解模板

对每个入选命令，按以下四部分讲解：

**命令 X：[中文概括]**

```
<具体命令，所有占位符已替换为示例值>
```

**"翻译"**：用一句通俗中文说明这条命令完成了什么。

**关键参数**（不超过 3 个）：
- `-p 9092`：连接的端口
- `--topic demo`：操作的资源名

**预期输出**：执行后学生应看到什么才算成功。

VALIDATE: 每个命令执行后停顿，让学生描述看到了什么，确认成功再继续。

## 四、最小化 Demo 框架

```
# ===== 第一步：环境确认 =====
# 确认服务在运行、可连接

# ===== 第二步：创建资源（如需要） =====
# 创建 topic/queue/bucket 等；如果中间件无需显式创建则跳过

# ===== 第三步：执行核心操作 =====
# 写入数据 / 提交配置 / 创建节点 / 上传文件

# ===== 第四步：验证操作结果 =====
# 读取/查询/下载，证明上一步确实生效

# ===== 第五步：查看运行状态 =====
# 查看统计/信息，增强学生对服务内部的感知

# ===== 第六步：清理（可选） =====
# 删除测试资源
```

**自大型验证**：
```
IF 学生说"这些命令我都会/太简单":
  ASK: "那你试着不用帮助，把 [核心命令1] 和 [核心命令2] 的完整参数写出来。"
  IF 写对 → "确实熟练。那我们跳到 Demo 验证一下。"
  IF 写错或遗漏参数 → "你漏了 [关键参数]，这个参数的作用是 [作用]。这就是细节陷阱。"
```

## 五、完整可运行 Demo 示例

以下是各模式的完整示例，所有占位符已替换为具体值，**学生复制即用**。

### 5.1 数据存取型（以 Redis 为例）

```
# 0. 确认 Redis 在运行
redis-cli ping
# 应返回: PONG

# 1. 写入数据
redis-cli SET myname "小明"
# 应返回: OK

# 2. 读取数据
redis-cli GET myname
# 应返回: "小明"

# 3. 检查键是否存在
redis-cli EXISTS myname
# 应返回: (integer) 1

# 4. 删除数据
redis-cli DEL myname
redis-cli GET myname
# 应返回: (nil)  ← 确认已删除
```

| 步骤 | 教师话术 |
|:---|:---|
| SET | "我们把 '小明' 这个值存到了叫 myname 的键里。就像给一个盒子贴了标签'小明'。" |
| GET | "现在把这个盒子打开，看看里面是不是'小明'。" |
| DEL | "把盒子扔掉，再去打开 —— 什么都没有了。" |

### 5.2 消息流型（以 Kafka 为例）

| 步骤 | Mac/Linux | Windows (PowerShell) |
|:---|:---|:---|
| 创建主题 | `kafka-topics.sh --create --topic demo --bootstrap-server localhost:9092` | `.\kafka-topics.bat --create --topic demo --bootstrap-server localhost:9092` |
| 生产消息 | `echo "hello" \| kafka-console-producer.sh --topic demo --bootstrap-server localhost:9092` | `"hello" \| .\kafka-console-producer.bat --topic demo --bootstrap-server localhost:9092` |
| 消费消息 | `kafka-console-consumer.sh --topic demo --from-beginning --max-messages 1 --bootstrap-server localhost:9092` | `.\kafka-console-consumer.bat --topic demo --from-beginning --max-messages 1 --bootstrap-server localhost:9092` |

### 5.3 配置驱动型（以 Nginx 为例）

```
# 1. 验证当前配置语法
nginx -t
# 应返回: syntax is ok

# 2. 重载配置（不中断服务）
nginx -s reload

# 3. 验证重载生效
curl -I http://localhost
# 应返回: HTTP/1.1 200 OK ← 确认服务正常
```

### 5.4 存储型（以 MinIO 为例）

```
# 1. 创建存储桶
mc mb myminio/demo-bucket

# 2. 上传文件
mc cp test.txt myminio/demo-bucket/

# 3. 列出文件
mc ls myminio/demo-bucket/
# 应列出: test.txt

# 4. 下载文件到本地
mc cp myminio/demo-bucket/test.txt ./downloaded.txt

# 5. 删除桶
mc rb myminio/demo-bucket --force
```

### 5.5 协调型（以 ZooKeeper 为例）

```
# 1. 连接并确认
zkCli.sh
# 执行 stat 确认连接成功

# 2. 创建节点
create /demo "hello"
# 应返回: Created /demo

# 3. 读取节点
get /demo
# 应返回: "hello"

# 4. 查看元信息
stat /demo

# 5. 删除节点
delete /demo
```

### 5.6 计算型（以 Flink 为例）

```
# 1. 提交作业
flink run -d examples/streaming/TopSpeedWindowing.jar

# 2. 查看作业列表
flink list
# 应看到刚提交的作业，状态为 RUNNING

# 3. 取消作业
flink cancel <job-id>
```

---

## 六、命令执行失败排查

| 现象 | 排查步骤 |
|:---|:---|
| "command not found" | 1) `which <command>` 或 `where <command>` (Windows) 确认是否安装 2) 检查 PATH 是否包含安装目录 3) 重启终端 4) 若用 Docker 部署，用 `docker exec` 进入容器执行 |
| "connection refused" | 1) 确认服务是否启动 `docker ps` 或 `systemctl status` 2) 确认端口是否正确 3) 是否监听 `127.0.0.1`（只允许本地连接） |
| "permission denied" | 1) 检查文件执行权限 `chmod +x` 2) 是否需要 `sudo` 3) 容器内的权限问题检查 UID |
| 输出和教程不一致 | 1) `--version` 检查版本差异 2) 某些参数在新版已废弃 3) locale 不同导致输出语言不同 |

---

## 七、边界情况处理

| 场景 | 处理方式 |
|:---|:---|
| 学生在错误目录执行命令 | "先用 `pwd` 看看当前在哪，用 `cd` 切换到正确目录。不确定的话，用 `ls` 确认目录内容。" |
| Docker CLI vs 本地 CLI 混淆 | "确认你使用的方式和部署步骤一致：之前用 Docker 部署的话，CLI 也需要在容器内执行，用 `docker exec -it <容器名> <命令>`。" |
| 学生想用 GUI 代替 CLI | "可以，但 CLI 更便于演示和自动化。学完原理后如果你想用 GUI 工具，我可以推荐。" |
| 学生敲错命令后环境混乱 | "没关系，99% 的命令错误都能恢复。先用 `pwd` 确认位置，再检查刚才的操作是否影响了后续步骤。最坏情况：Docker 容器重新启动即可恢复干净环境。" |
