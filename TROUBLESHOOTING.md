# OpenClaw Troubleshooting 手册

_遇到问题时的解决方案_

---

## 目录

<!-- 目录自动生成 -->

---

## Gateway 相关

### Gateway 无法启动

**症状**：运行 `openclaw gateway start` 失败

**排查步骤**：
1. 检查端口占用：`lsof -i :8080`
2. 查看详细日志：`openclaw gateway start -v`
3. 检查配置：`openclaw config show`

**解决方案**：
- 端口被占用的，找出占用进程并停止
- 配置问题，根据报错调整配置

---

### Gateway 经常断开

**症状**：服务运行一段时间后自动断开

**排查步骤**：
1. 检查系统日志
2. 检查网络稳定性
3. 查看 `openclaw logs`

---

## Agent 相关

### Agent 无响应

**排查步骤**：
1. 查看会话状态：`openclaw sessions list`
2. 检查 agent 配置是否正确
3. 重启 agent

---

### Agent 配置丢失

**解决方案**：
- 从备份恢复：`agents/{agent}/agent/backup/`
- 详见「备份恢复」章节

---

## Skills 相关

### Skill 安装失败

**排查步骤**：
1. 检查网络连接
2. 查看 skill 官方文档
3. 尝试重新安装

---

## 备份与恢复

### 从备份恢复配置

```bash
# 解压备份
tar -xzf {date}_backup.tar.gz -C /path/to/agent/agent/

# 恢复文件
cp IDENTITY.md SOUL.md USER.md /path/to/agent/agent/
```

---

## 常见错误码

| 错误码 | 说明 | 解决方案 |
|:---|:---|:---|
| E001 | Gateway 未运行 | `openclaw gateway start` |
| E002 | 认证失败 | 检查 auth-profiles.json |
| E003 | 端口被占用 | 找出占用进程并停止 |

---

## 其他

### 待补充...

---

_本手册由 大圣 维护_
