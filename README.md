# OmniBox 镜像备份

从 Docker Hub 的 `lampon/omnibox` 定期同步到本仓库的 GitHub Container Registry（GHCR），方便官方镜像不可用时自行拉取。

- 源镜像：https://hub.docker.com/r/lampon/omnibox
- 同步目标：`ghcr.io/becauseyour/omnibox`
- 同步标签：`latest`（同时打 `stable`）、`beta`
- 同步方式：GitHub Actions 每周自动 + 可手动触发

## 拉取方式

### 公开拉取（若 Package 已设为 Public）

```bash
docker pull ghcr.io/becauseyour/omnibox:latest
docker pull ghcr.io/becauseyour/omnibox:beta
```

### 私有 Package（推荐先登录）

```bash
# 用 GitHub Personal Access Token（至少 read:packages）
echo YOUR_GITHUB_TOKEN | docker login ghcr.io -u becauseyour --password-stdin

docker pull ghcr.io/becauseyour/omnibox:latest
docker pull ghcr.io/becauseyour/omnibox:beta
```

## 运行示例（与你现有命令对应）

**稳定版（latest）**

```bash
docker run -d \
  --name omnibox \
  --restart unless-stopped \
  -p 7123:7023 \
  -v /data:/app/data \
  -e TZ=Asia/Shanghai \
  ghcr.io/becauseyour/omnibox:latest
```

**Beta 版**

```bash
docker run -d \
  --name omniboxbeta \
  --restart unless-stopped \
  -p 7811:7811 \
  -v /data:/app/data \
  -e TZ=Asia/Shanghai \
  ghcr.io/becauseyour/omnibox:beta
```

> 注意：端口以镜像实际暴露为准。官方 latest 常见为 `7023`，beta 可能不同，请按实际映射。

## 手动触发同步

1. 打开本仓库 **Actions** 页
2. 选择 **Mirror OmniBox images to GHCR**
3. 点 **Run workflow**

首次运行成功后，到仓库 **Packages**（或 https://github.com/users/becauseyour/packages ）查看 `omnibox` 包。

如需对外公开拉取，在 Package 设置里把 Visibility 改为 **Public**。

## 说明

- 本仓库仅做镜像备份与拉取便利，不包含 OmniBox 源码。
- 官方项目与镜像归属原作者；使用请遵守其许可与免责声明。
