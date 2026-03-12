# 使用官方Python运行时作为基础镜像，指定平台为linux/amd64以确保与ACK集群兼容
FROM --platform=linux/amd64 python:3.9

# 设置工作目录
WORKDIR /app

# 复制当前目录内容到工作目录
COPY . /app

# 安装依赖
RUN pip install --no-cache-dir -r requirements.txt

# 暴露端口
EXPOSE 8000

# 运行应用
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000", "--noreload"]