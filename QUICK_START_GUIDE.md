# ORCA 快速开始指南

本指南帮助你根据选择的方向快速搭建 ORCA 项目的基础结构。

---

## 📋 前提条件

在开始之前，请确保已经：

- [ ] 阅读了 [详细分析报告](DETAILED_ANALYSIS.md)
- [ ] 查看了 [技术栈建议](TECH_STACK_RECOMMENDATIONS.md)
- [ ] 了解了 [架构方案](ARCHITECTURE_PROPOSALS.md)
- [ ] 确定了项目方向

---

## 🎯 方向选择检查清单

### 我应该选择哪个方向？

回答以下问题来确定最适合的方向：

**Q1: 项目的主要用途是什么？**
- [ ] A. 处理和分析大量数据 → **数据处理平台**
- [ ] B. 构建可扩展的业务服务 → **微服务平台**
- [ ] C. 机器学习模型训练和部署 → **AI/ML平台**
- [ ] D. 提供标准的API服务 → **通用API平台**

**Q2: 预期的数据量级？**
- [ ] A. TB级以上 → **数据处理平台**
- [ ] B. GB级，需要实时处理 → **微服务/API平台**
- [ ] C. 主要是模型和参数 → **AI/ML平台**

**Q3: 团队技能栈？**
- [ ] A. Python为主 → **数据处理** 或 **AI/ML平台**
- [ ] B. Go/Java为主 → **微服务平台**
- [ ] C. 全栈JavaScript → **API平台**

---

## 🚀 快速开始（按方向）

### 方向1: Python数据处理平台

#### Step 1: 初始化项目结构

```bash
# 创建目录结构
mkdir -p src/orca/{api,core,models,services,utils}
mkdir -p tests/{unit,integration}
mkdir -p config
mkdir -p scripts
mkdir -p docs

# 创建 __init__.py
touch src/orca/__init__.py
touch src/orca/api/__init__.py
touch src/orca/core/__init__.py
touch src/orca/models/__init__.py
touch src/orca/services/__init__.py
touch src/orca/utils/__init__.py
```

#### Step 2: 创建 pyproject.toml

```bash
cat > pyproject.toml << 'EOF'
[project]
name = "orca"
version = "0.1.0"
description = "ORCA Data Processing Platform"
requires-python = ">=3.11"
dependencies = [
    "fastapi[all]>=0.104.0",
    "uvicorn[standard]>=0.24.0",
    "pydantic>=2.5.0",
    "sqlalchemy>=2.0.0",
    "asyncpg>=0.29.0",
    "redis>=5.0.0",
    "pandas>=2.1.0",
    "numpy>=1.26.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-asyncio>=0.21.0",
    "pytest-cov>=4.1.0",
    "ruff>=0.1.0",
    "mypy>=1.7.0",
    "black>=23.0.0",
]

[tool.ruff]
line-length = 88
target-version = "py311"

[tool.black]
line-length = 88
target-version = ['py311']

[tool.mypy]
python_version = "3.11"
warn_return_any = true
warn_unused_configs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
EOF
```

#### Step 3: 创建主应用

```bash
cat > src/orca/main.py << 'EOF'
"""ORCA Main Application"""
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(
    title="ORCA Data Platform",
    version="0.1.0",
    description="Open Resource Collaboration Architecture"
)

# 配置 CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/")
async def root():
    return {
        "message": "Welcome to ORCA",
        "version": "0.1.0",
        "status": "running"
    }

@app.get("/health")
async def health():
    return {"status": "healthy"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
EOF
```

#### Step 4: 创建配置文件

```bash
cat > config/settings.py << 'EOF'
"""Application Configuration"""
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    app_name: str = "ORCA"
    debug: bool = False

    # Database
    database_url: str = "postgresql+asyncpg://user:pass@localhost/orca"

    # Redis
    redis_url: str = "redis://localhost:6379/0"

    # API
    api_v1_prefix: str = "/api/v1"

    class Config:
        env_file = ".env"

settings = Settings()
EOF
```

#### Step 5: 创建启动脚本

```bash
cat > scripts/run_dev.sh << 'EOF'
#!/bin/bash
# Development run script

echo "Starting ORCA in development mode..."

# Create virtual environment if it doesn't exist
if [ ! -d "venv" ]; then
    echo "Creating virtual environment..."
    python3 -m venv venv
fi

# Activate virtual environment
source venv/bin/activate

# Install dependencies
echo "Installing dependencies..."
pip install -e ".[dev]"

# Run the application
echo "Running application..."
uvicorn src.orca.main:app --reload --host 0.0.0.0 --port 8000
EOF

chmod +x scripts/run_dev.sh
```

#### Step 6: 启动开发环境

```bash
# 创建虚拟环境
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate  # Windows

# 安装依赖
pip install -e ".[dev]"

# 运行应用
python src/orca/main.py

# 或使用脚本
./scripts/run_dev.sh
```

访问 http://localhost:8000 查看API
访问 http://localhost:8000/docs 查看Swagger文档

---

### 方向2: Go微服务平台

#### Step 1: 初始化Go模块

```bash
# 初始化Go模块
go mod init github.com/rxmao/orca

# 创建目录结构
mkdir -p cmd/server
mkdir -p internal/{handler,service,repository,model,middleware,config}
mkdir -p pkg/{errors,logger,utils}
mkdir -p api/proto
mkdir -p configs
mkdir -p scripts
```

#### Step 2: 创建主程序

```bash
cat > cmd/server/main.go << 'EOF'
package main

import (
    "fmt"
    "log"
    "net/http"

    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()

    r.GET("/", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{
            "message": "Welcome to ORCA",
            "version": "0.1.0",
            "status":  "running",
        })
    })

    r.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "healthy"})
    })

    port := ":8080"
    fmt.Printf("Server starting on %s\n", port)
    if err := r.Run(port); err != nil {
        log.Fatal(err)
    }
}
EOF
```

#### Step 3: 添加依赖

```bash
# 安装 Gin 框架
go get -u github.com/gin-gonic/gin

# 其他常用依赖
go get -u gorm.io/gorm
go get -u gorm.io/driver/postgres
go get -u github.com/go-redis/redis/v8
go get -u github.com/spf13/viper
```

#### Step 4: 创建配置

```bash
cat > configs/config.yaml << 'EOF'
app:
  name: "ORCA"
  version: "0.1.0"
  port: 8080
  mode: "development"

database:
  host: "localhost"
  port: 5432
  user: "postgres"
  password: "password"
  dbname: "orca"

redis:
  host: "localhost"
  port: 6379
  password: ""
  db: 0
EOF
```

#### Step 5: 运行应用

```bash
# 运行
go run cmd/server/main.go

# 或编译后运行
go build -o bin/orca cmd/server/main.go
./bin/orca
```

---

### 方向3: AI/ML平台

#### Step 1: 基础设置（基于Python）

```bash
# 使用方向1的基础结构，然后添加ML特定目录
mkdir -p src/orca/ml/{models,training,serving,monitoring}
mkdir -p experiments
mkdir -p models
mkdir -p datasets
```

#### Step 2: 添加ML依赖

```bash
cat >> pyproject.toml << 'EOF'

[project.optional-dependencies]
ml = [
    "torch>=2.1.0",
    "transformers>=4.35.0",
    "scikit-learn>=1.3.0",
    "mlflow>=2.8.0",
    "optuna>=3.4.0",
]
EOF
```

#### Step 3: 创建训练模板

```bash
cat > src/orca/ml/training/trainer.py << 'EOF'
"""Model Training Module"""
import mlflow
from typing import Dict, Any

class Trainer:
    def __init__(self, config: Dict[str, Any]):
        self.config = config

    def train(self, train_data, val_data):
        with mlflow.start_run():
            # Log parameters
            mlflow.log_params(self.config)

            # Training logic here
            model = self.build_model()
            # ... training code

            # Log metrics
            metrics = self.evaluate(model, val_data)
            mlflow.log_metrics(metrics)

            return model

    def build_model(self):
        # Model building logic
        pass

    def evaluate(self, model, data):
        # Evaluation logic
        return {"accuracy": 0.9}
EOF
```

---

### 方向4: TypeScript/Node.js API平台

#### Step 1: 初始化项目

```bash
# 初始化 npm 项目
npm init -y

# 安装 TypeScript
npm install -D typescript @types/node ts-node

# 初始化 TypeScript 配置
npx tsc --init

# 创建目录结构
mkdir -p src/{api,services,models,utils,config}
mkdir -p tests
```

#### Step 2: 安装依赖

```bash
# Express 框架
npm install express
npm install -D @types/express

# 其他依赖
npm install dotenv cors helmet
npm install prisma @prisma/client
npm install redis ioredis
```

#### Step 3: 创建主应用

```bash
cat > src/index.ts << 'EOF'
import express, { Express, Request, Response } from 'express';
import dotenv from 'dotenv';

dotenv.config();

const app: Express = express();
const port = process.env.PORT || 3000;

app.use(express.json());

app.get('/', (req: Request, res: Response) => {
  res.json({
    message: 'Welcome to ORCA',
    version: '0.1.0',
    status: 'running'
  });
});

app.get('/health', (req: Request, res: Response) => {
  res.json({ status: 'healthy' });
});

app.listen(port, () => {
  console.log(`⚡️ Server running on port ${port}`);
});
EOF
```

#### Step 4: 配置脚本

```bash
# 添加到 package.json
cat > package.json << 'EOF'
{
  "name": "orca",
  "version": "0.1.0",
  "scripts": {
    "dev": "ts-node src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "test": "jest"
  }
}
EOF
```

---

## 🐳 Docker化（通用）

### 创建 Dockerfile

```dockerfile
# Python 示例
FROM python:3.11-slim

WORKDIR /app

COPY pyproject.toml .
RUN pip install -e .

COPY . .

EXPOSE 8000

CMD ["python", "src/orca/main.py"]
```

### 创建 docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/orca
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - db
      - redis

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: orca
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### 运行

```bash
docker-compose up -d
```

---

## ✅ 验证清单

完成快速开始后，验证以下内容：

- [ ] 应用能够成功启动
- [ ] 访问根路径返回欢迎信息
- [ ] /health 端点返回健康状态
- [ ] API文档可访问（如果是FastAPI）
- [ ] 数据库连接成功
- [ ] Redis连接成功
- [ ] 测试可以运行
- [ ] Docker镜像可以构建

---

## 📚 下一步

完成快速开始后，建议：

1. **配置CI/CD**
   - GitHub Actions
   - GitLab CI
   - Jenkins

2. **添加测试**
   - 单元测试
   - 集成测试
   - E2E测试

3. **完善文档**
   - API文档
   - 架构文档
   - 部署文档

4. **实现核心功能**
   - 根据需求逐步实现
   - 保持代码质量
   - 定期重构

5. **监控和日志**
   - 集成日志系统
   - 设置监控告警
   - 性能追踪

---

## 🆘 故障排查

### 常见问题

**Q: Python依赖安装失败**
```bash
# 升级pip
pip install --upgrade pip

# 使用国内源
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple -e ".[dev]"
```

**Q: Go模块下载慢**
```bash
# 使用国内代理
go env -w GOPROXY=https://goproxy.cn,direct
```

**Q: Node模块安装失败**
```bash
# 清除缓存
npm cache clean --force

# 使用淘宝镜像
npm config set registry https://registry.npmmirror.com
```

**Q: Docker构建失败**
```bash
# 清理Docker缓存
docker system prune -a

# 重新构建
docker-compose build --no-cache
```

---

## 📖 相关文档

- [详细分析](DETAILED_ANALYSIS.md)
- [技术栈建议](TECH_STACK_RECOMMENDATIONS.md)
- [架构方案](ARCHITECTURE_PROPOSALS.md)
- [项目状态](PROJECT_STATUS.md)

---

**需要帮助？** 查看项目 Issues 或联系维护者。
