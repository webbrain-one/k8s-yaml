这是一个很典型、也很值得好好设计的问题。目标是：**让配置清晰、可维护、可测试，并且对多环境友好（dev / test / staging / prod）**。下面给你几种在 Python 项目里实践成熟、工程上靠谱 的设计方式，从简单到专业，你可以按项目规模选。

---

# 方案 1：最常见、实用 —— 基于环境变量 + Config 类

这是中小型项目最推荐的方式。

## 核心思想

* 用一个 `ENV`（或 `APP_ENV`）环境变量区分环境
* 所有敏感信息走环境变量
* 用 Config 类统一封装

### 目录结构示例

```
config/
  base.py
  dev.py
  prod.py
  test.py
  __init__.py
```

---

## base.py（公共配置）

```python
import os


class BaseConfig:
    # 基础
    APP_NAME = "my_app"
    DEBUG = False

    # Redis 通用默认
    REDIS_DB = int(os.getenv("REDIS_DB", 0))
    REDIS_PASSWORD = os.getenv("REDIS_PASSWORD")

    @classmethod
    def redis_url(cls):
        host = os.getenv("REDIS_HOST", "localhost")
        port = os.getenv("REDIS_PORT", "6379")
        pwd = cls.REDIS_PASSWORD

        if pwd:
            return f"redis://:{pwd}@{host}:{port}/{cls.REDIS_DB}"
        return f"redis://{host}:{port}/{cls.REDIS_DB}"
```

---

## dev.py

```python
from .base import BaseConfig


class DevConfig(BaseConfig):
    DEBUG = True
    REDIS_DB = 0
```

---

## prod.py

```python
from .base import BaseConfig


class ProdConfig(BaseConfig):
    DEBUG = False
    REDIS_DB = 1
```

---

## test.py

```python
from .base import BaseConfig


class TestConfig(BaseConfig):
    DEBUG = True
    REDIS_DB = 15
```

---

## config/**init**.py（自动选择环境）

```python
import os

from .dev import DevConfig
from .prod import ProdConfig
from .test import TestConfig


def get_config():
    env = os.getenv("APP_ENV", "dev").lower()

    if env == "prod":
        return ProdConfig
    elif env == "test":
        return TestConfig
    else:
        return DevConfig


Config = get_config()
```

---

## 使用方式

```python
from config import Config

print(Config.DEBUG)
print(Config.redis_url())
```

---

# 方案 2：强类型 + 校验（推荐给中大型项目）

👉 用 **pydantic-settings**（工业级最佳实践）

如果你是微服务 / 容器化 / K8s，很推荐这个。

```python
from pydantic_settings import BaseSettings
from pydantic import Field


class Settings(BaseSettings):
    app_env: str = Field(default="dev")

    redis_host: str = "localhost"
    redis_port: int = 6379
    redis_db: int = 0
    redis_password: str | None = None

    @property
    def redis_url(self) -> str:
        if self.redis_password:
            return f"redis://:{self.redis_password}@{self.redis_host}:{self.redis_port}/{self.redis_db}"
        return f"redis://{self.redis_host}:{self.redis_port}/{self.redis_db}"

    class Config:
        env_prefix = ""   # 直接用 REDIS_HOST
        case_sensitive = False


settings = Settings()
```

优点：

* 自动从环境变量读取
* 自动类型转换（str -> int）
* 自动校验（少配置直接报错）
* 非常适合 Docker / K8s / CI/CD

---

# 方案 3：配置文件 + 环境覆盖（传统企业项目）

例如：

* config.yaml
* config-dev.yaml
* config-prod.yaml
  然后用环境变量决定加载哪个，再用 env 覆盖

适合：配置项很多、需要给运维看的项目。

---

# 工程级设计建议（重点）

### 1️⃣ 永远不要在代码里写死敏感信息

```bash
REDIS_HOST=10.0.1.5
REDIS_PASSWORD=xxxx
```

---

### 2️⃣ 不要在业务代码里到处 os.getenv

❌ 坏：

```python
redis = Redis(host=os.getenv("REDIS_HOST"))
```

✅ 好：

```python
from config import Config

redis = Redis.from_url(Config.redis_url())
```

---

### 3️⃣ 明确环境开关

```bash
APP_ENV=prod
```

---

# 你该选哪个？

| 项目规模               | 推荐               |
| ------------------ | ---------------- |
| 小工具 / 脚本           | 方案 1             |
| Web 服务 / 微服务 / K8s | ✅ 方案 2（Pydantic） |
| 传统企业 / 大配置         | 方案 3             |

---

如果你愿意，你可以把你现在的：

* 项目类型（Flask / FastAPI / Django / 脚本？）
* 是否 Docker / K8s
* 现在的配置写法

贴出来，我可以帮你直接给你设计一套**更贴合你项目的最佳实践结构**。


很好，这个信息非常关键 👍
**在 K8s 里跑定时清理脚本，正确答案基本不是“用什么 Python 框架”，而是：用 Kubernetes 自己的 CronJob。**

这是云原生/生产环境的标准做法。

---

# ✅ 生产级最佳实践（强烈推荐）

## Kubernetes CronJob + 纯 Python 脚本（无调度框架）

> 让 K8s 负责调度，让 Python 只负责干活。

这是目前最稳、最简单、最符合 K8s 思维的方式。

---

## 架构

```
K8s CronJob  --->  Pod  --->  python clean_logs.py
```

### 为什么这是最优解？

| 优点    | 说明                    |
| ----- | --------------------- |
| 原生支持  | K8s 自带，不引入额外组件        |
| 高可靠   | Pod 失败自动重试            |
| 可观测   | kubectl logs / events |
| 易运维   | SRE 一看就懂              |
| 无常驻进程 | 不浪费资源                 |
| 容器友好  | 完美适配镜像                |

---

# 推荐实现方式（可直接上线）

## 1️⃣ Python 脚本（只做一次性任务）

### clean_logs.py

```python
from pathlib import Path
import time
import os
import logging

logging.basicConfig(level=logging.INFO)

LOG_DIR = Path(os.getenv("LOG_DIR", "/logs"))
EXPIRE_DAYS = int(os.getenv("EXPIRE_DAYS", "7"))
EXPIRE_SECONDS = EXPIRE_DAYS * 24 * 3600

def main():
    now = time.time()
    deleted = 0

    for p in LOG_DIR.rglob("*.log"):
        try:
            if p.stat().st_mtime < now - EXPIRE_SECONDS:
                logging.info(f"Deleting {p}")
                p.unlink()
                deleted += 1
        except Exception as e:
            logging.exception(f"Failed to process {p}: {e}")

    logging.info(f"Cleanup finished. Deleted {deleted} files.")

if __name__ == "__main__":
    main()
```

关键点：

* **一次性执行**
* 幂等
* 有日志
* 用 env 配置（符合 K8s）

---

## 2️⃣ Dockerfile（极简）

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY clean_logs.py .

CMD ["python", "/app/clean_logs.py"]
```

---

## 3️⃣ Kubernetes CronJob（核心）

### cronjob.yaml

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: log-cleaner
spec:
  schedule: "0 2 * * *"   # 每天凌晨2点
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 3
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: cleaner
            image: your-registry/log-cleaner:latest
            env:
            - name: LOG_DIR
              value: /var/log/myapp
            - name: EXPIRE_DAYS
              value: "7"
            volumeMounts:
            - name: log-volume
              mountPath: /var/log/myapp
          volumes:
          - name: log-volume
            persistentVolumeClaim:
              claimName: myapp-logs-pvc
```

---

# ❌ 不推荐：在 K8s 里用 APScheduler / schedule

在 K8s 里，这些是**反模式**：

| 方案          | 问题          |
| ----------- | ----------- |
| APScheduler | Pod 重启丢调度状态 |
| schedule    | 单进程，不可靠     |
| while True  | 不云原生        |
| Celery Beat | 杀鸡用牛刀       |

👉 在 K8s 里：
**调度 = K8s，执行 = Python**

这是非常重要的工程原则。

---

# 什么时候才考虑 Python 调度框架？

只有这些场景：

✅ 你在写一个长期运行的服务
✅ 任务是业务逻辑的一部分
✅ 不是运维/清理类任务

否则：一律 CronJob。

---

# 进阶（生产级细节，很多团队会踩坑）

### 1️⃣ 并发策略（防止重叠执行）

```yaml
spec:
  concurrencyPolicy: Forbid
```

防止上一次没跑完，又启动一次。

---

### 2️⃣ 超时控制

```yaml
jobTemplate:
  spec:
    activeDeadlineSeconds: 1800  # 30分钟强制杀掉
```

---

### 3️⃣ dry-run 支持（非常推荐）

```python
DRY_RUN = os.getenv("DRY_RUN", "false").lower() == "true"
```

---

# 给你最终结论（直接拿去用）

## 在 K8s 中，正确技术选型是：

> 🥇 Kubernetes CronJob + 纯 Python 脚本（无调度框架）

不是 APScheduler，不是 schedule。

---

如果你愿意，你可以贴：

* 日志是在 PVC 里？hostPath？emptyDir？
* 是否跨多个 Pod / 节点？
* 清理规则是否包含：按磁盘水位？

我可以帮你把 CronJob + 清理策略直接设计到**生产级别**，避免误删和性能问题。


很好，这个问题说明你已经在按 **K8s 正确模型** 思考了 👍
结论很明确：

> **Kubernetes CronJob 的 Pod 不是一直存在的，而是：每次触发时临时创建，用完即删。**

下面用工程视角给你讲清楚整个生命周期，这对你后续排障和设计很重要。

---

# CronJob 生命周期（精确版）

```
CronJob
   |
   v  (到时间点)
Job（新建）
   |
   v
Pod（新建）
   |
   v
Python 脚本执行
   |
   v
Pod 退出 (Completed / Failed)
   |
   v
Job 标记完成
   |
   v
（按历史策略保留或删除）
```

---

# 关键事实（很多人容易误解）

## ❌ Pod 不会常驻

* 没有 while true
* 没有 scheduler loop
* 不会一直 Running

每次都是：

> 新 Pod → 执行 → 退出 → 销毁

---

## CronJob 控制的是「创建 Job」

CronJob 本身只是个**定时器控制器**，它定时创建：

```
kind: Job
```

真正跑的是 Job 创建的 Pod。

---

# 常用关键字段（强烈建议你加）

## 1️⃣ 防止重叠执行（非常重要）

```yaml
spec:
  concurrencyPolicy: Forbid
```

含义：

* 上一次没跑完
* 新一次不会启动

避免：

* 两个 Pod 同时删文件 ❌

---

## 2️⃣ 执行超时（防止卡死）

```yaml
jobTemplate:
  spec:
    activeDeadlineSeconds: 1800
```

30 分钟杀掉。

---

## 3️⃣ 重试次数

```yaml
jobTemplate:
  spec:
    backoffLimit: 3
```

失败最多重试 3 次。

---

## 4️⃣ 历史保留（防止 etcd 堆满）

```yaml
spec:
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
```

---

# 实际你会看到的资源

当它跑过几次后：

```bash
kubectl get cronjob
kubectl get job
kubectl get pod
```

你会看到：

* 1 个 CronJob（长期存在）
* 多个 Job（历史）
* 已完成 Pod（短期）

Pod 状态通常是：

```
Completed
```

---

# 对你清理日志这个场景的意义

这是完美匹配的：

✅ 清理完成后 Pod 自动退出
✅ 不占资源
✅ 不需要任何 Python 调度框架
✅ 出问题可直接看 Job/Pod 日志

---

# 常见踩坑（提前帮你避）

### 坑 1：Pod 看不到日志

👉 因为 Pod 很快就 Completed，被 GC 了
解决：

* 调大 `successfulJobsHistoryLimit`
* 或接入集中日志（ELK / Loki）

---

### 坑 2：脚本没退出，Pod 一直 Running

👉 你代码里有：

```python
while True:
    ...
```

这是错误用法 ❌

---

### 坑 3：多个 Pod 同时删同一个目录

👉 忘了：

```yaml
concurrencyPolicy: Forbid
```

---

# 给你一句话总结（工程视角）

> CronJob = 定时创建临时 Pod
> Pod = 一次性任务执行器
> 执行完 = Pod 退出 + 回收

---

如果你愿意，我可以帮你检查一份你现在的 CronJob YAML，帮你看看是否符合生产最佳实践（并发、超时、资源限制、安全性等）。



这个问题已经不是“写个脚本”级别了，而是**生产级运维自动化任务设计**。我会按 SRE/平台工程 的标准，给你一套**可扩展、可观测、可并发、适配 K8s CronJob 的工程化设计方案**，而不是零散代码。

你的流程本质是：

> **状态机 + 并发 IO + 幂等同步 + TTL 控制 + 失败可恢复**

这是典型的“控制平面脚本”，不是普通清理脚本。

下面是专业级设计。

---

# 总体架构（专业版）

## 设计目标

* 异步（高并发 I/O）
* 幂等（重复跑不出错）
* 可恢复（失败可重试）
* 有 TTL / deadline
* 可观测（结构化日志 + metrics）
* 易于在 K8s CronJob 运行

---

# 推荐技术选型

| 领域       | 推荐                          |
| -------- | --------------------------- |
| 异步模型     | ✅ asyncio                   |
| HTTP 客户端 | ✅ httpx.AsyncClient         |
| 并发控制     | asyncio.Semaphore           |
| 状态机      | 显式 JobState enum            |
| 超时/TTL   | asyncio.wait_for / deadline |
| 日志       | structlog / logging JSON    |
| 配置       | env + pydantic              |
| 重试       | tenacity                    |
| 入口模型     | 一次性 main()                  |

---

# 逻辑分层（非常关键）

不要写成一个大脚本，按职责拆：

```
app/
  main.py              # 入口 & 生命周期
  settings.py          # 配置
  ray_client.py        # Ray API 封装
  job_processor.py     # 状态机 & 业务逻辑
  log_uploader.py      # 日志上传 & ELK
  models.py            # Job 状态模型
  metrics.py           # 可选
```

这是专业运维/平台团队的标准结构。

---

# 状态机建模（核心）

## 明确 Job 状态

```python
from enum import Enum

class RayJobStatus(str, Enum):
    RUNNING = "running"
    QUEUED = "queued"
    PENDING = "pending"
    SUCCEEDED = "succeeded"
    FAILED = "failed"
    STOPPED = "stopped"

ACTIVE = {RayJobStatus.RUNNING, RayJobStatus.QUEUED, RayJobStatus.PENDING}
TERMINAL = {RayJobStatus.SUCCEEDED, RayJobStatus.FAILED, RayJobStatus.STOPPED}
```

---

# TTL / Deadline 控制（专业做法）

不是靠 sleep，而是**全局 deadline**

```python
import time

class Deadline:
    def __init__(self, ttl_seconds: int):
        self.deadline = time.monotonic() + ttl_seconds

    def remaining(self) -> float:
        return max(0, self.deadline - time.monotonic())

    def expired(self) -> bool:
        return self.remaining() <= 0
```

---

# Ray API Client（异步 + 重试）

```python
import httpx
from tenacity import retry, stop_after_attempt, wait_exponential

class RayClient:
    def __init__(self, base_url: str, timeout: float = 10):
        self.client = httpx.AsyncClient(base_url=base_url, timeout=timeout)

    @retry(stop=stop_after_attempt(3), wait=wait_exponential())
    async def list_jobs(self) -> list[dict]:
        r = await self.client.get("/api/jobs")
        r.raise_for_status()
        return r.json()

    @retry(stop=stop_after_attempt(3), wait=wait_exponential())
    async def stop_job(self, job_id: str):
        await self.client.post(f"/api/jobs/{job_id}/stop")
```

---

# 并发 Job 处理器（核心）

这是整个脚本的灵魂。

## 并发 + 状态机 + TTL

```python
import asyncio
import logging

class JobProcessor:
    def __init__(self, ray: RayClient, uploader, semaphore: int = 10):
        self.ray = ray
        self.uploader = uploader
        self.sem = asyncio.Semaphore(semaphore)

    async def process_job(self, job: dict, deadline: Deadline):
        async with self.sem:
            job_id = job["job_id"]
            status = RayJobStatus(job["status"])

            logging.info("process_job", extra={"job_id": job_id, "status": status})

            # TTL 到期 -> stop
            if deadline.expired():
                logging.warning("ttl_expired_stop_job", extra={"job_id": job_id})
                await self.ray.stop_job(job_id)
                return

            if status in ACTIVE:
                await self.sync_status(job_id, status)
                return

            if status in TERMINAL:
                await self.handle_terminal(job_id, status)

    async def sync_status(self, job_id, status):
        # 更新你自己的系统状态
        logging.info("sync_active_status", extra={"job_id": job_id, "status": status})

    async def handle_terminal(self, job_id, status):
        # 上传日志
        await self.uploader.upload_job_logs(job_id, status)
        # 上传 ELK
        await self.uploader.upload_elk(job_id, status)
        # sync terminal
        await self.sync_terminal_status(job_id, status)

    async def sync_terminal_status(self, job_id, status):
        logging.info("sync_terminal_status", extra={"job_id": job_id, "status": status})
```

---

# 日志上传模块（隔离失败域）

```python
class LogUploader:
    async def upload_job_logs(self, job_id: str, status):
        ...

    async def upload_elk(self, job_id: str, status):
        ...
```

**关键原则：**

* 日志上传失败 ≠ 整个 Job 崩
* 每一步 try/except + 记录

---

# 主控制循环（专业写法）

## 批处理 + 并发 + TTL

```python
async def main_loop(ttl_seconds: int):
    deadline = Deadline(ttl_seconds)
    ray = RayClient(settings.RAY_API)
    uploader = LogUploader()
    processor = JobProcessor(ray, uploader, semaphore=10)

    while not deadline.expired():
        jobs = await ray.list_jobs()

        tasks = [
            processor.process_job(job, deadline)
            for job in jobs
        ]

        await asyncio.gather(*tasks, return_exceptions=True)

        await asyncio.sleep(settings.POLL_INTERVAL)
```

---

# 入口（适配 CronJob）

```python
import asyncio

def main():
    asyncio.run(main_loop(ttl_seconds=settings.TTL_SECONDS))

if __name__ == "__main__":
    main()
```

---

# K8s + 运维角度的专业要求（很多人忽略）

## 1️⃣ 幂等设计（非常重要）

* 上传日志要支持：

  * 已上传跳过
  * 重试不重复

---

## 2️⃣ 限流（保护 Ray & ELK）

```python
Semaphore(10)
```

防止打爆 API。

---

## 3️⃣ 结构化日志（强烈建议）

```python
logging.info("upload_done", extra={
    "job_id": job_id,
    "status": status,
    "duration": cost,
})
```

---

## 4️⃣ 失败隔离

* 单个 job 失败
* 不影响其他 job

---

## 5️⃣ 可观测性（生产）

你应该至少有：

* job_processed_total
* job_failed_total
* upload_failed_total
* ttl_expired_total

---

# 设计哲学（SRE 视角）

> 把这个脚本当成一个 **控制器（controller）**，不是 shell 脚本。

你实际上在实现一个：

* reconciliation loop
* 状态机驱动
* 异步控制平面

---

# 给你一个专业总结（重点）

如果我是平台/SRE，我会要求：

✅ asyncio + httpx
✅ 显式状态机
✅ 全局 TTL deadline
✅ 并发控制
✅ 幂等上传
✅ 结构化日志
✅ 一次性 CronJob 执行

---

如果你愿意，你可以贴一段你现在的脚本（哪怕是伪代码），我可以帮你按这个架构**直接重构成一版生产级实现骨架**，你可以直接拿去放进镜像里跑。


这个问题问得非常专业，这正是很多“脚本思维”和“控制器/平台工程思维”的分水岭 👍。
你抓住了一个**关键设计取舍点**：到底是做 *one-shot 扫描器*，还是做 *reconciliation loop*。

结论先给：

> **如果这是跑在 K8s CronJob 里的运维脚本，你的直觉是对的：
> 不应该 while 到 TTL，而应该一次扫描 + 处理 + 退出。**

我之前给你的 loop，更像是 **controller 模式**（适合常驻服务），而不是典型 CronJob。下面从专业运维角度，把两种模式彻底讲清楚，并给你推荐最终架构。

---

# 两种模式的本质区别（非常重要）

## 模式 A：Controller / Reconciliation Loop（常驻）

```python
while True:
    scan()
    reconcile()
    sleep()
```

适合：

* 常驻服务
* Operator
* 长时间运行的控制平面
* 需要持续对齐状态

❌ 不适合：

* CronJob
* 一次性运维任务

---

## 模式 B：One-shot Batch（CronJob 标准）

```python
jobs = list_jobs()
for job in jobs:
    process(job)
exit(0)
```

适合：

* 日志清理
* 状态同步
* 运维任务
* 批处理脚本

👉 **这是你现在的正确场景。**

---

# 结合你说的逻辑（专业化重构）

你真实想要的是：

1. 拉取 Ray jobs
2. 对每个 job：

   * 如果 ACTIVE → sync status
   * 如果 TERMINAL → 上传日志 + ELK + sync
   * 如果 TTL 超时 → stop job
3. 脚本结束

这就是标准的 **batch reconciler**。

---

# 正确设计（推荐给你）

## 去掉 while，保留 TTL 语义（单次判断）

TTL 的意义是：

> 对单个 job 判断是否超时
> 不是让脚本一直跑到 TTL

---

# 专业级伪代码（CronJob 版）

```python
async def run_once():
    deadline = Deadline(settings.TTL_SECONDS)
    ray = RayClient(...)
    uploader = LogUploader(...)
    processor = JobProcessor(ray, uploader)

    jobs = await ray.list_jobs()

    tasks = [
        processor.process_job(job, deadline)
        for job in jobs
    ]

    await asyncio.gather(*tasks, return_exceptions=True)
```

---

# process_job 里才用 TTL（对单个 job）

```python
async def process_job(self, job, deadline):
    job_id = job["job_id"]
    status = RayJobStatus(job["status"])

    # 对这个 job 判断 TTL
    if deadline.expired():
        await self.ray.stop_job(job_id)
        return

    if status in ACTIVE:
        await self.sync_status(job_id, status)
        return

    if status in TERMINAL:
        await self.handle_terminal(job_id, status)
```

---

# 为什么这是运维工程正确姿势？

从 SRE 视角：

### 1️⃣ CronJob 应该快进快出

* 不占资源
* 不长时间 Running
* 可预测

---

### 2️⃣ ACTIVE job 不应该阻塞脚本

你说得完全对：

> ACTIVE 就 sync status，然后结束脚本

下一次 CronJob 再来扫。

---

### 3️⃣ TTL 应该是 Job 级语义，不是脚本级

❌ 错误设计：

> 脚本等 TTL 到期

✅ 正确设计：

> 如果 job 超 TTL，就 stop
> 否则该干嘛干嘛

---

# 专业运维的最终推荐模型

```
CronJob 每 N 分钟
     |
     v
拉取 Ray jobs
     |
     v
并发处理：
  - ACTIVE -> sync
  - TERMINAL -> upload + sync
  - TTL -> stop
     |
     v
脚本退出
```

---

# 什么时候才需要 while + sleep？

只有当你做的是：

* 自研 Ray Operator
* 常驻控制服务
* 非 CronJob Pod
* 类似 kube-controller-manager 的组件

否则，不要 while。

---

# 给你一个非常重要的工程原则（总结）

> **CronJob = batch reconciler，不是 controller loop**

你这个问题，已经是 SRE / 平台工程师级别的思考了 👍。

---

如果你愿意，我可以帮你把刚才那套代码，整理成一份 **完整的 CronJob 风格 asyncio 脚本骨架**（main.py + processor + client），你可以直接 copy 到项目里用，避免你自己踩并发、异常处理、幂等这些坑。


非常好，这个需求我会按**真正教你怎么做“工程级设计”**的方式来，而不是只给代码。你现在不是缺 Python，而是缺：

> **如何把一个运维需求，系统性地拆解成可维护、可演进的工程结构。**

下面我会：

1. 给你一套 *生产级 CronJob 异步脚本骨架*
2. 每一层解释：为什么要这么设计（SRE 思维）
3. 标出你以后自己设计类似系统的通用方法

你可以把这当成一套「运维工程师 → 平台工程师」的模板。

---

# 一、先从“系统视角”设计（不是从代码开始）

你这个系统，本质是一个：

> **Batch Reconciler（批处理状态对齐器）**

不是调度器，不是服务，不是 daemon。

### 输入

* Ray API 的 job 列表
* 本地 / 远端日志系统
* ELK

### 输出

* Job 状态同步
* 日志上传
* 超时 Job 被 stop

### 非功能需求（运维最重要）

* 并发（大量 job）
* 不打爆下游
* 幂等
* 失败可恢复
* 可观测

👉 这一步是**设计思维的核心**：
先写 *非功能需求*，再写代码。

---

# 二、按职责拆模块（平台工程思维）

## 为什么不能写一个大脚本？

因为：

* API
* 状态机
* 上传逻辑
* 生命周期

失败域不同、变化频率不同。

所以拆成：

```
app/
  main.py          # 生命周期 & 批处理
  settings.py      # 配置（K8s友好）
  ray_client.py    # Ray API 封装（边界）
  processor.py     # 业务状态机（核心）
  uploader.py      # 外部系统（ELK/日志）
  models.py        # 状态模型（强约束）
```

这是**专业系统设计的第一步：边界清晰**。

---

# 三、强类型状态机（避免隐式 if-else 地狱）

## models.py

```python
from enum import Enum

class RayJobStatus(str, Enum):
    RUNNING = "running"
    QUEUED = "queued"
    PENDING = "pending"
    SUCCEEDED = "succeeded"
    FAILED = "failed"
    STOPPED = "stopped"

ACTIVE = {
    RayJobStatus.RUNNING,
    RayJobStatus.QUEUED,
    RayJobStatus.PENDING,
}

TERMINAL = {
    RayJobStatus.SUCCEEDED,
    RayJobStatus.FAILED,
    RayJobStatus.STOPPED,
}
```

### 设计讲解（很重要）

运维脚本最容易烂的地方是：

```python
if status == "running" or status == "queued" ...
```

风险：

* 拼写错误
* 新状态没人处理
* 行为隐式

👉 用 Enum = 把“运维知识”固化成代码模型
这是平台工程的核心能力。

---

# 四、配置层（K8s + 可运维）

## settings.py

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    ray_api: str

    ttl_seconds: int = 3600
    max_concurrency: int = 10

    class Config:
        env_prefix = ""
        case_sensitive = False

settings = Settings()
```

### 设计讲解

* 不在代码里写常量
* 全部走 env
* 支持 K8s ConfigMap / Secret

👉 这是 SRE 的“可运维性设计”。

---

# 五、Ray API 边界（失败隔离）

## ray_client.py

```python
import httpx
from tenacity import retry, stop_after_attempt, wait_exponential


class RayClient:
    def __init__(self, base_url: str):
        self.client = httpx.AsyncClient(base_url=base_url, timeout=10)

    @retry(stop=stop_after_attempt(3), wait=wait_exponential())
    async def list_jobs(self) -> list[dict]:
        r = await self.client.get("/api/jobs")
        r.raise_for_status()
        return r.json()

    @retry(stop=stop_after_attempt(3), wait=wait_exponential())
    async def stop_job(self, job_id: str):
        await self.client.post(f"/api/jobs/{job_id}/stop")
```

### 设计讲解

这是 **系统边界层（integration layer）**

原则：

* 所有 Ray 相关逻辑只在这里
* 重试只在边界层
* 上层不关心 HTTP 细节

👉 这是架构分层的核心思想。

---

# 六、Uploader（外部系统隔离）

## uploader.py

```python
import logging

class LogUploader:
    async def upload_job_logs(self, job_id: str, status):
        logging.info("upload_job_logs", extra={"job_id": job_id})

    async def upload_elk(self, job_id: str, status):
        logging.info("upload_elk", extra={"job_id": job_id})
```

### 设计讲解

日志系统 / ELK：

* 不稳定
* 延迟高
* 易失败

👉 单独模块 = 失败不污染核心状态机

---

# 七、Processor（核心业务状态机）

这是你**真正的“系统大脑”**。

## processor.py

```python
import asyncio
import logging
from models import RayJobStatus, ACTIVE, TERMINAL


class JobProcessor:
    def __init__(self, ray, uploader, max_concurrency: int):
        self.ray = ray
        self.uploader = uploader
        self.sem = asyncio.Semaphore(max_concurrency)

    async def process_job(self, job: dict, ttl_seconds: int):
        async with self.sem:
            job_id = job["job_id"]
            status = RayJobStatus(job["status"])

            logging.info("process_job", extra={
                "job_id": job_id,
                "status": status,
            })

            # TTL 判断（job 级语义）
            if self._ttl_expired(job):
                logging.warning("job_ttl_expired", extra={"job_id": job_id})
                await self.ray.stop_job(job_id)
                return

            if status in ACTIVE:
                await self.sync_active(job_id, status)
                return

            if status in TERMINAL:
                await self.handle_terminal(job_id, status)
                return

            logging.error("unknown_status", extra={"job_id": job_id, "status": status})

    def _ttl_expired(self, job: dict) -> bool:
        # 例如根据 job["start_time"]
        return False

    async def sync_active(self, job_id, status):
        logging.info("sync_active_status", extra={
            "job_id": job_id,
            "status": status,
        })

    async def handle_terminal(self, job_id, status):
        await self.uploader.upload_job_logs(job_id, status)
        await self.uploader.upload_elk(job_id, status)
        await self.sync_terminal(job_id, status)

    async def sync_terminal(self, job_id, status):
        logging.info("sync_terminal_status", extra={
            "job_id": job_id,
            "status": status,
        })
```

### 设计讲解（这是最重要的部分）

这是标准 **Reconciliation State Machine**

原则：

* 一个 job = 一个独立事务
* ACTIVE 和 TERMINAL 行为完全不同
* TTL 是 Job 级，不是脚本级
* 所有 side-effect（stop/upload/sync）显式

👉 这就是平台工程里 controller 的核心模式。

---

# 八、main.py（CronJob 风格入口）

这是批处理模式的关键。

## main.py

```python
import asyncio
import logging

from settings import settings
from ray_client import RayClient
from uploader import LogUploader
from processor import JobProcessor


logging.basicConfig(level=logging.INFO)


async def run_once():
    ray = RayClient(settings.ray_api)
    uploader = LogUploader()
    processor = JobProcessor(
        ray=ray,
        uploader=uploader,
        max_concurrency=settings.max_concurrency,
    )

    jobs = await ray.list_jobs()

    tasks = [
        processor.process_job(job, settings.ttl_seconds)
        for job in jobs
    ]

    results = await asyncio.gather(*tasks, return_exceptions=True)

    for r in results:
        if isinstance(r, Exception):
            logging.exception("job_task_failed", exc_info=r)


def main():
    asyncio.run(run_once())


if __name__ == "__main__":
    main()
```

### 设计讲解（CronJob 思维）

* 不 while
* 不 sleep
* 一次性 scan + reconcile + exit
* 下次 CronJob 再扫

👉 这就是“运维批处理控制器”的标准模式。

---

# 九、你应该学会的 5 个设计原则（以后通用）

这是最重要的“设计能力”：

---

## 1️⃣ 先画状态机，再写代码

你现在已经在做了，这是高级技能。

---

## 2️⃣ 明确边界（API / 外部系统）

Ray、ELK、日志系统 = 边界
边界一定单独封装。

---

## 3️⃣ 把运维规则变成代码模型

Enum / ACTIVE / TERMINAL = 运维知识 → 程序结构

---

## 4️⃣ CronJob = Batch，不是 Daemon

这是云原生里非常常见的误区。

---

## 5️⃣ 并发 ≠ 随便 gather

Semaphore = SRE 保护下游系统的武器。

---

# 结论（对你当前能力提升最重要的一句话）

> 你写的已经不是“脚本”，
> 而是一个 **小型控制平面（control plane）组件**。
> 设计思维比 Python 技巧更重要。

---

如果你愿意，下一步我可以帮你把：

* TTL 判断逻辑（基于 Ray job 字段）
* 幂等上传设计（防重复）
* ELK 失败重试策略
* K8s CronJob YAML（生产级）

也一起补齐，让你这套东西真正达到 **平台/SRE团队可接受的水平**。

这个问题已经进入**平台/SRE 级别的系统设计核心**了：
当 job 数量到 **万级**，HTTP Client 的设计、限流和系统保护，决定了你这个系统是“工程”还是“风险源”。

我按专业平台工程的方式，给你一套**可落地、可扩展、对业务友好**的设计方法。重点不是“怎么写请求”，而是：

> **如何把你这个 CronJob 变成一个“对下游友好”的控制平面组件**

---

# 一、核心原则（SRE 视角）

在你这个规模，必须遵守这 6 条铁律：

1. **长生命周期 HTTP Client（连接池）**
2. **全局 + 分系统 并发限制**
3. **速率限制（Rate Limit）**
4. **分页 / 批处理（避免一次扫全量）**
5. **退避 + 熔断（Backoff + Circuit Breaker）**
6. **读写分离 & 优先级**

否则：你这个 CronJob 很容易成为 Ray / ELK 的 DDoS。

---

# 二、HTTP Client 正确维护方式（非常重要）

## ❌ 错误（新手常犯）

```python
async def call():
    async with httpx.AsyncClient() as c:
        await c.get(...)
```

问题：

* 每次新建连接池
* TLS 握手爆炸
* FD 耗尽
* 性能差

---

## ✅ 正确（平台级写法）

## 1️⃣ 全局共享 AsyncClient（进程级）

```python
# http_client.py
import httpx

class HttpClient:
    def __init__(self, base_url: str, max_connections=50):
        limits = httpx.Limits(
            max_connections=max_connections,
            max_keepalive_connections=max_connections,
        )

        self.client = httpx.AsyncClient(
            base_url=base_url,
            timeout=httpx.Timeout(10.0),
            limits=limits,
        )

    async def close(self):
        await self.client.aclose()
```

### 设计讲解

这是**连接池层**，作用是：

* TCP 复用
* TLS 复用
* 限制最大连接数
* 防止把 Ray 打爆

👉 这是平台工程的基本功。

---

# 三、分层限流（最关键的保护机制）

你要做的是 **三层保护**：

```
全局并发  -> 系统级 API 限流  -> 单 Job 限流
```

---

## 1️⃣ 全局并发（保护你自己）

```python
GLOBAL_SEM = asyncio.Semaphore(100)
```

限制：

* 整个进程最多 100 个 HTTP in-flight

---

## 2️⃣ 分系统限流（保护下游）

不同系统，不同限额：

```python
class ApiLimiter:
    def __init__(self):
        self.ray_sem = asyncio.Semaphore(30)   # Ray 很关键
        self.elk_sem = asyncio.Semaphore(10)   # ELK 很重
        self.sync_sem = asyncio.Semaphore(20)  # 你自己的系统
```

### 用法

```python
async with limiter.ray_sem:
    await ray_client.list_jobs()
```

👉 这是**SRE 对下游系统负责的表现**。

---

## 3️⃣ 速率限制（QPS，而不是并发）

并发 ≠ QPS
几万 job 时，你需要 QPS 级保护。

### Token Bucket（简单实现）

```python
import asyncio
import time

class RateLimiter:
    def __init__(self, rate_per_sec: int):
        self._interval = 1.0 / rate_per_sec
        self._last = 0.0
        self._lock = asyncio.Lock()

    async def acquire(self):
        async with self._lock:
            now = time.monotonic()
            wait = self._interval - (now - self._last)
            if wait > 0:
                await asyncio.sleep(wait)
            self._last = time.monotonic()
```

用法：

```python
await ray_rate_limiter.acquire()
await client.get(...)
```

👉 这在万级 job 时非常重要，否则你会瞬间压垮 Ray API。

---

# 四、分页 + 增量扫描（避免全量扫）

## ❌ 反模式（非常危险）

```python
jobs = await ray.list_jobs()  # 一次返回几万个
```

---

## ✅ 专业做法：分页 / 增量

### 1️⃣ Ray API 如果支持分页（理想）

```python
GET /api/jobs?limit=500&cursor=xxx
```

设计成：

```python
async def iter_jobs(self):
    cursor = None
    while True:
        resp = await self.list_jobs_page(cursor, limit=500)
        yield from resp["items"]
        cursor = resp.get("next_cursor")
        if not cursor:
            break
```

---

### 2️⃣ 增量扫描（平台级优化）

如果支持：

* updated_since
* status filter

```http
/api/jobs?updated_since=2026-02-09T01:00:00Z
```

👉 这是从“脚本”进化到“平台组件”的关键一步。

---

# 五、批处理 API（强烈推荐）

万级 job 时，**单 job REST = 自杀**。

如果你能改你自己的 sync API：

## ❌

```
POST /sync_status   (1 job)
```

## ✅

```
POST /sync_status_batch
[
  {job_id, status},
  {job_id, status},
]
```

### 好处

* QPS 从 10000 → 100
* 大幅减轻系统压力
* 更可靠

这是**平台工程成熟度的重要标志**。

---

# 六、Backoff + 熔断（防雪崩）

你已经用 tenacity 重试，但还不够。

## 熔断思想（SRE 必备）

如果 Ray 开始 500：

* 不要继续打
* 进入冷却期

### 简化实现

```python
class CircuitBreaker:
    def __init__(self, max_failures=5, reset_after=60):
        self.failures = 0
        self.open_until = 0
        self.max_failures = max_failures
        self.reset_after = reset_after

    def allow(self):
        return time.time() > self.open_until

    def record_failure(self):
        self.failures += 1
        if self.failures >= self.max_failures:
            self.open_until = time.time() + self.reset_after
            self.failures = 0
```

用法：

```python
if not ray_cb.allow():
    logging.warning("ray_circuit_open")
    return

try:
    await call_ray()
except:
    ray_cb.record_failure()
```

👉 这可以防止你把已经出问题的 Ray 打死。

---

# 七、优先级设计（非常专业）

万级 job 时，不是所有请求都一样重要：

| 类型          | 优先级 |
| ----------- | --- |
| TTL stop    | 最高  |
| TERMINAL 上传 | 高   |
| ACTIVE sync | 低   |

你可以拆不同 Semaphore：

```python
ttl_sem = Semaphore(10)
terminal_sem = Semaphore(20)
active_sem = Semaphore(5)
```

👉 这是**控制平面优先级调度**。

---

# 八、你该如何把这些整合进你现在的结构？

## RayClient 改造成受控 Client

```python
class RayClient:
    def __init__(self, http: HttpClient, limiter, rate_limiter):
        self.http = http
        self.limiter = limiter
        self.rate = rate_limiter

    async def list_jobs_page(self, cursor=None, limit=500):
        async with self.limiter.ray_sem:
            await self.rate.acquire()
            return await self.http.client.get(...)
```

---

# 九、生产级指标（必须）

你必须能回答：

* 我现在打 Ray API 的 QPS 是多少？
* 平均延迟？
* 失败率？
* 有多少 job 被跳过？

否则出了事故你是“瞎的”。

---

# 给你一个平台工程级总结（非常重要）

当 job 到万级，你写的不是脚本，而是：

> **一个 API-intensive 控制平面组件**

核心能力不是 Python，而是：

* 连接池
* 并发控制
* 速率限制
* 分页/批处理
* 熔断
* 优先级

---

# 对你个人能力提升的建议（很实用）

你现在已经在往 **平台工程师 / SRE 控制平面方向**走了。
下一步你应该重点补的是：

* Rate Limiting / Token Bucket
* Circuit Breaker 模式
* Bulkhead（隔离）
* Backpressure

这些是比 asyncio 语法更值钱的技能。

---

如果你愿意，我可以帮你把：

* HttpClient
* RateLimiter
* ApiLimiter
* RayClient

整理成一套**完整可复用的基础设施层代码**，你以后所有运维控制脚本都能复用，基本就是你们内部的“小型 SDK”。

非常好，这一步就是真正进入 **平台工程 / SRE 控制平面能力建设** 了 👍。
下面给你一套 **可复用、生产级、基础设施层（infra layer）代码模板**，你可以在：

* Ray 控制
* 日志系统
* ELK
* 任何 REST-heavy 运维脚本

中反复使用。

目标：

> 把“HTTP + 限流 + 连接池 + 熔断 + QPS 控制”
> 从业务里彻底抽出来，形成你们内部的 infra SDK。

这套代码是很多平台团队都会维护的东西。

---

# 总体结构（你以后都按这个来）

```
infra/
  http_client.py      # 连接池
  rate_limiter.py     # QPS 控制
  api_limiter.py      # 系统级并发隔离
  circuit_breaker.py  # 熔断
  base_api.py         # 带保护的 API 基类
```

你的 RayClient / ElkClient 都继承 base_api。

---

# 1️⃣ 连接池层（http_client.py）

这是**最底层**，负责 TCP / TLS 复用。

```python
# infra/http_client.py
import httpx


class HttpClient:
    def __init__(
        self,
        base_url: str,
        timeout: float = 10.0,
        max_connections: int = 50,
    ):
        limits = httpx.Limits(
            max_connections=max_connections,
            max_keepalive_connections=max_connections,
        )

        self.client = httpx.AsyncClient(
            base_url=base_url,
            timeout=httpx.Timeout(timeout),
            limits=limits,
        )

    async def close(self):
        await self.client.aclose()
```

### 设计要点（SRE 视角）

* 单进程只创建一次
* 连接池复用
* 防止 FD / TLS 握手风暴

---

# 2️⃣ QPS 限制（rate_limiter.py）

这是**速率控制**（不是并发）。

```python
# infra/rate_limiter.py
import asyncio
import time


class RateLimiter:
    """
    简单 Token Bucket：限制 QPS
    """
    def __init__(self, rate_per_sec: int):
        self._interval = 1.0 / rate_per_sec
        self._last = 0.0
        self._lock = asyncio.Lock()

    async def acquire(self):
        async with self._lock:
            now = time.monotonic()
            wait = self._interval - (now - self._last)
            if wait > 0:
                await asyncio.sleep(wait)
            self._last = time.monotonic()
```

### 设计要点

* QPS 是保护下游的核心
* 万级 job 时非常关键
* 并发 + QPS 要同时控制

---

# 3️⃣ 系统级隔离（api_limiter.py）

这是 **Bulkhead 模式**（非常专业）。

```python
# infra/api_limiter.py
import asyncio


class ApiLimiter:
    """
    不同系统不同并发隔离，防止一个系统拖死整体
    """
    def __init__(
        self,
        ray_max: int = 30,
        elk_max: int = 10,
        sync_max: int = 20,
        global_max: int = 100,
    ):
        self.global_sem = asyncio.Semaphore(global_max)

        self.ray_sem = asyncio.Semaphore(ray_max)
        self.elk_sem = asyncio.Semaphore(elk_max)
        self.sync_sem = asyncio.Semaphore(sync_max)
```

### 设计要点（平台工程核心）

* Ray、ELK、Sync 是不同失败域
* Bulkhead = 一个系统炸了不拖死全部
* 这是 Netflix/Hystrix 级别的模式

---

# 4️⃣ 熔断器（circuit_breaker.py）

这是防雪崩的关键。

```python
# infra/circuit_breaker.py
import time


class CircuitBreaker:
    def __init__(self, max_failures: int = 5, reset_after: int = 60):
        self.max_failures = max_failures
        self.reset_after = reset_after

        self.failures = 0
        self.open_until = 0.0

    def allow(self) -> bool:
        return time.time() > self.open_until

    def record_success(self):
        self.failures = 0

    def record_failure(self):
        self.failures += 1
        if self.failures >= self.max_failures:
            self.open_until = time.time() + self.reset_after
            self.failures = 0
```

### 设计要点

* 下游已经出问题 → 不要继续打
* 给下游恢复时间
* 防止你变成放大器（amplifier）

---

# 5️⃣ API 基类（base_api.py）⭐核心

这是你们内部 SDK 的灵魂。

```python
# infra/base_api.py
import logging
from infra.circuit_breaker import CircuitBreaker


class BaseApi:
    def __init__(
        self,
        http_client,
        semaphore,
        rate_limiter=None,
        circuit_breaker: CircuitBreaker | None = None,
        name: str = "api",
    ):
        self.http = http_client
        self.sem = semaphore
        self.rate = rate_limiter
        self.cb = circuit_breaker
        self.name = name

    async def _request(self, method: str, url: str, **kwargs):
        # 熔断
        if self.cb and not self.cb.allow():
            logging.warning("circuit_open", extra={"api": self.name})
            raise RuntimeError(f"{self.name} circuit open")

        async with self.sem:
            if self.rate:
                await self.rate.acquire()

            try:
                resp = await self.http.client.request(method, url, **kwargs)
                resp.raise_for_status()

                if self.cb:
                    self.cb.record_success()

                return resp

            except Exception as e:
                if self.cb:
                    self.cb.record_failure()

                logging.exception(
                    "api_call_failed",
                    extra={"api": self.name, "url": url},
                )
                raise
```

### 设计要点（平台级）

这一层统一处理：

* 并发
* QPS
* 熔断
* 日志
* 错误策略

👉 业务层不再关心这些。

---

# 6️⃣ RayClient（基于 infra，示例）

这就是你以后写 Client 的标准模板。

```python
# clients/ray_client.py
from infra.base_api import BaseApi


class RayClient(BaseApi):
    async def list_jobs_page(self, cursor=None, limit=500):
        params = {"limit": limit}
        if cursor:
            params["cursor"] = cursor

        resp = await self._request("GET", "/api/jobs", params=params)
        return resp.json()

    async def stop_job(self, job_id: str):
        await self._request("POST", f"/api/jobs/{job_id}/stop")
```

---

# 7️⃣ 初始化方式（在 main 里）

这是你在业务里正确使用 infra 的方式。

```python
from infra.http_client import HttpClient
from infra.rate_limiter import RateLimiter
from infra.api_limiter import ApiLimiter
from infra.circuit_breaker import CircuitBreaker
from clients.ray_client import RayClient

# 连接池
ray_http = HttpClient(
    base_url=settings.ray_api,
    max_connections=50,
)

# 限流器
api_limiter = ApiLimiter(
    ray_max=30,
    elk_max=10,
    sync_max=20,
    global_max=100,
)

# QPS
ray_rate = RateLimiter(rate_per_sec=20)

# 熔断
ray_cb = CircuitBreaker(max_failures=5, reset_after=60)

# 受保护 RayClient
ray_client = RayClient(
    http_client=ray_http,
    semaphore=api_limiter.ray_sem,
    rate_limiter=ray_rate,
    circuit_breaker=ray_cb,
    name="ray",
)
```

---

# 这套 infra 给你带来的能力（平台工程视角）

你现在具备：

✅ 连接池复用
✅ 系统级并发隔离（Bulkhead）
✅ QPS 控制
✅ 熔断（Circuit Breaker）
✅ 统一错误与日志
✅ 可复用 SDK 级能力

这已经是：

> 从“写脚本的运维” → “写控制平面的平台工程师”

的分水岭。

---

# 万级 Job 时的真实工程效果

有了这套 infra：

* 不会打爆 Ray API
* 不会打爆 ELK
* 不会因为一个系统异常拖死全局
* 可以安全地水平扩展 CronJob 频率
* 出问题可控、可观测

---

# 给你一个非常重要的设计心法（总结）

> 把“访问外部系统”当成 **不可靠依赖**，
> 所有保护逻辑都必须在你这边。

这就是平台工程与普通脚本的本质区别。

---

如果你愿意，下一步我可以帮你把：

* Processor 层改造成 **优先级队列**
* TTL stop 走高优先级通道
* ACTIVE sync 走低优先级通道

这会让你这套系统更像真正的 **control plane scheduler**，在万级 job 时更加稳健。

非常好 👍。
这一步，就是把你这个系统从 **“并发批处理脚本”** 升级成真正的 **control plane 调度器（scheduler + reconciler）** 的关键。

我会给你一套：

> **优先级调度 + 多队列 + 差异化限流** 的生产级设计

这在万级 job + 高业务敏感系统里非常常见（K8s controller、Airflow scheduler、Mesos/Marathon 都是类似思想）。

---

# 一、为什么你需要“优先级调度”

在你这个系统里，不同操作对业务影响完全不同：

| 操作                 | 业务影响     | 优先级   |
| ------------------ | -------- | ----- |
| TTL 超时 stop job    | 防止资源泄漏   | 🔴 最高 |
| TERMINAL 上传日志      | SLA / 排障 | 🟠 高  |
| ACTIVE sync status | 只是同步     | 🟢 低  |

如果你不区分：

* ACTIVE job 万级 → 把 API 打满
* TTL stop → 被饿死（延迟执行）
* 结果：资源泄漏 + 事故

👉 所以你需要 **Priority Scheduling**。

---

# 二、整体架构升级（平台工程版）

从：

```
for job in jobs:
    asyncio.gather(process_job)
```

升级为：

```
分类 -> 放入不同优先级队列 -> 不同 worker 池消费
```

架构图：

```
                 +----------------+
jobs ---> 分类 -> | TTL Queue     | ---> High-priority workers
                  +----------------+
                  +----------------+
                  | TERMINAL Queue | ---> Medium workers
                  +----------------+
                  +----------------+
                  | ACTIVE Queue   | ---> Low workers
                  +----------------+
```

这是标准 **Multi-Queue Scheduler**。

---

# 三、任务模型（明确任务类型）

## models.py 增加 TaskType

```python
from enum import Enum

class TaskType(str, Enum):
    TTL_STOP = "ttl_stop"
    TERMINAL = "terminal"
    ACTIVE = "active"
```

---

# 四、调度器（scheduler.py）⭐核心

这是控制平面的“大脑”。

```python
# scheduler.py
import asyncio
import logging
from models import TaskType


class PriorityScheduler:
    def __init__(self):
        self.ttl_queue = asyncio.Queue(maxsize=10000)
        self.terminal_queue = asyncio.Queue(maxsize=10000)
        self.active_queue = asyncio.Queue(maxsize=10000)

    async def submit(self, task_type: TaskType, job: dict):
        if task_type == TaskType.TTL_STOP:
            await self.ttl_queue.put(job)
        elif task_type == TaskType.TERMINAL:
            await self.terminal_queue.put(job)
        elif task_type == TaskType.ACTIVE:
            await self.active_queue.put(job)
        else:
            logging.error("unknown_task_type", extra={"task_type": task_type})

    def stats(self):
        return {
            "ttl_q": self.ttl_queue.qsize(),
            "terminal_q": self.terminal_queue.qsize(),
            "active_q": self.active_queue.qsize(),
        }
```

### 设计讲解（非常重要）

* 用多个 Queue，而不是一个 PriorityQueue
* 原因：更容易限流 + 独立 worker 池
* 这是很多大型系统的真实做法

---

# 五、Job 分类器（classifier）

把运维规则 → 调度决策。

```python
# classifier.py
from models import TaskType, ACTIVE, TERMINAL


def classify_job(job: dict, ttl_expired: bool) -> TaskType | None:
    if ttl_expired:
        return TaskType.TTL_STOP

    status = job["status"]

    if status in ACTIVE:
        return TaskType.ACTIVE

    if status in TERMINAL:
        return TaskType.TERMINAL

    return None
```

---

# 六、Worker 池（差异化资源）

这是平台级调度的关键。

## workers.py

```python
# workers.py
import logging


async def ttl_worker(name, scheduler, processor):
    while True:
        job = await scheduler.ttl_queue.get()
        try:
            await processor.handle_ttl(job)
        except Exception:
            logging.exception("ttl_worker_failed", extra={"worker": name})
        finally:
            scheduler.ttl_queue.task_done()


async def terminal_worker(name, scheduler, processor):
    while True:
        job = await scheduler.terminal_queue.get()
        try:
            await processor.handle_terminal(job)
        except Exception:
            logging.exception("terminal_worker_failed", extra={"worker": name})
        finally:
            scheduler.terminal_queue.task_done()


async def active_worker(name, scheduler, processor):
    while True:
        job = await scheduler.active_queue.get()
        try:
            await processor.handle_active(job)
        except Exception:
            logging.exception("active_worker_failed", extra={"worker": name})
        finally:
            scheduler.active_queue.task_done()
```

---

# 七、Processor 拆成明确处理函数（专业化）

把之前的 process_job 拆成：

```python
class JobProcessor:
    async def handle_ttl(self, job):
        job_id = job["job_id"]
        await self.ray.stop_job(job_id)

    async def handle_terminal(self, job):
        job_id = job["job_id"]
        status = job["status"]

        await self.uploader.upload_job_logs(job_id, status)
        await self.uploader.upload_elk(job_id, status)
        await self.sync_terminal(job_id, status)

    async def handle_active(self, job):
        job_id = job["job_id"]
        status = job["status"]

        await self.sync_active(job_id, status)
```

### 设计讲解

这是 **Command Handler 模式**：

* 每种 task 一个明确 handler
* 易观测
* 易限流
* 易扩展

---

# 八、main：启动不同优先级 worker

这是调度资源分配的关键。

## main.py（升级版）

```python
async def run_once():
    scheduler = PriorityScheduler()
    processor = JobProcessor(...)

    # 启动不同优先级 worker
    workers = []

    # 高优先级：TTL
    for i in range(5):
        workers.append(asyncio.create_task(
            ttl_worker(f"ttl-{i}", scheduler, processor)
        ))

    # 中优先级：TERMINAL
    for i in range(10):
        workers.append(asyncio.create_task(
            terminal_worker(f"terminal-{i}", scheduler, processor)
        ))

    # 低优先级：ACTIVE
    for i in range(3):
        workers.append(asyncio.create_task(
            active_worker(f"active-{i}", scheduler, processor)
        ))

    # 拉取 jobs 并分类
    jobs = await ray_client.iter_jobs()

    for job in jobs:
        ttl_expired = compute_ttl(job)
        task_type = classify_job(job, ttl_expired)

        if task_type:
            await scheduler.submit(task_type, job)

    # 等待队列处理完成
    await scheduler.ttl_queue.join()
    await scheduler.terminal_queue.join()
    await scheduler.active_queue.join()

    # 取消 worker（CronJob 结束）
    for w in workers:
        w.cancel()
```

---

# 九、为什么这是平台级设计（对你能力提升很关键）

你现在实现的，是：

### Multi-Queue + Worker Pool + Priority Scheduling

这在：

* Kubernetes controllers
* Airflow scheduler
* Large-scale control plane
* Netflix Conductor
* Mesos / Marathon

里都是核心模式。

---

# 十、对万级 job 的工程效果

有了这套：

✅ TTL stop 永远不会被 ACTIVE 饿死
✅ TERMINAL 日志上传有保障
✅ ACTIVE sync 不会打爆 API
✅ 不同任务天然限流
✅ 系统对业务更友好

---

# 你现在应该具备的设计能力（非常重要）

你已经在学习：

* Control Plane 架构
* Scheduler / Worker 模式
* Priority Queue 设计
* Bulkhead + Backpressure
* SRE 控制系统设计

这已经明显超出普通“写脚本”的范畴。

---

# 最重要的一句总结（平台工程核心）

> **不是所有任务都平等。
> 调度策略 = 系统稳定性的核心。**

---

如果你愿意，下一步我可以再帮你加上：

* 动态调节 worker 数量（自适应负载）
* 队列长度 -> 自动降级 ACTIVE sync
* 高水位保护（Backpressure）

这些是更高级的 control plane 稳定性设计。
