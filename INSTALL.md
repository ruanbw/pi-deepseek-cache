# pi-deepseek-cache 安装指南

## 安装方式

有三种方式将扩展注册到 pi 中：

### 方式 1: 使用 `pi install` 命令（推荐）

这是最简单的方式，pi 会自动处理依赖和配置。

> 本包**无运行时依赖**：`@earendil-works/pi-ai` / `pi-coding-agent` / `pi-tui` 由 pi 宿主提供（声明为 `peerDependencies: "*"`），pi 安装时使用 `--omit=peer`，因此不会额外下载任何包。

```bash
# 安装到全局（所有项目可用）
pi install ./pi-deepseek-cache

# 安装到当前项目（仅当前项目可用）
pi install ./pi-deepseek-cache --local
```

安装后，扩展会自动加载，无需额外配置。

### 方式 2: 手动复制到扩展目录

#### 全局安装（所有项目可用）

```bash
# 创建扩展目录（如果不存在）
mkdir -p ~/.pi/agent/extensions/deepseek-cache

# 复制扩展文件
cp pi-deepseek-cache/index.ts ~/.pi/agent/extensions/deepseek-cache/

# 验证安装
ls -la ~/.pi/agent/extensions/deepseek-cache/
```

#### 项目级安装（仅当前项目可用）

```bash
# 创建扩展目录（如果不存在）
mkdir -p .pi/extensions/deepseek-cache

# 复制扩展文件
cp pi-deepseek-cache/index.ts .pi/extensions/deepseek-cache/

# 验证安装
ls -la .pi/extensions/deepseek-cache/
```

### 方式 3: 修改 settings.json

#### 全局配置

编辑 `~/.pi/agent/settings.json`：

```json
{
  "extensions": ["/path/to/pi-deepseek-cache/index.ts"]
}
```

#### 项目级配置

编辑 `.pi/settings.json`（在项目根目录）：

```json
{
  "extensions": ["/path/to/pi-deepseek-cache/index.ts"]
}
```

## 验证安装

### 方法 1: 使用 `pi list` 命令

```bash
pi list
```

应该能看到已安装的扩展。

### 方法 2: 启动 pi 并检查扩展加载

```bash
pi --extension ./pi-deepseek-cache/index.ts --print "test"
```

如果看到扩展加载成功的消息，说明安装成功。

### 方法 3: 检查扩展目录

```bash
# 检查全局扩展目录
ls -la ~/.pi/agent/extensions/

# 检查项目级扩展目录
ls -la .pi/extensions/
```

## 配置模型

扩展本身不要求任何 API Key，也不要求 provider 叫 `deepseek`：它读的是模型目录里当前模型的 `cost`，以及响应里的 `usage`。两种典型配置：

### 方式 1: 官方 DeepSeek provider

官方 provider 会额外启用官方峰谷价目表（$0.006/$0.3 峰值、谷值减半）。

```bash
export DEEPSEEK_API_KEY=sk-...
pi --model deepseek/deepseek-flash
```

永久生效：把 `export DEEPSEEK_API_KEY=sk-...` 加进 `~/.zshrc` 或 `~/.bashrc`，然后 `source ~/.zshrc`。

### 方式 2: 第三方部署（OpenAI 兼容端点）

在 `~/.pi/agent/models.json` 里加一个 provider（router / 自建 vLLM / 托管服务均可），并**把单价填准**——对非官方 provider，这里是节省额唯一信任的依据：

```jsonc
{
  "providers": {
    "my-router": {
      "api": "openai-completions",
      "baseUrl": "https://my-router.example/v1",
      "apiKey": "...",
      "models": [
        {
          "id": "deepseek-v4.1-flash",
          "name": "DeepSeek V4.1 Flash (my-router)",
          "contextWindow": 1000000,
          "maxTokens": 384000,
          "cost": { "input": 0.15, "output": 0.28, "cacheRead": 0.003, "cacheWrite": 0 },
        },
      ],
    },
  },
}
```

```bash
pi --model my-router/deepseek-v4.1-flash
```

要点：

- 第三方 provider **不做峰谷折半**（峰谷是 DeepSeek 的计费策略，不是宿主的）；单价直接取 `cost.cacheRead` / `cost.input`。
- `cost` 缺省或 `input` 为 0（免费 / 未标价模型）时，`/cache-stats` 的「预估节省」显示 `—`，不编数字。
- 端点若不上报命中 token（`usage` 里没有 `prompt_cache_hit_tokens` / `prompt_tokens_details.cached_tokens`），命中率会恒为 0% —— 这是端点的限制，不是扩展的问题。
- 自建引擎的 prefix cache 通常**按实例**，一次 miss 可能是 router 把你换到了另一个副本。router 若能固定会话后端（magpie 用 `compat.sendSessionAffinityHeaders`），保持开启。

## 使用扩展

### 启动 pi

```bash
# 官方 DeepSeek
pi --model deepseek/deepseek-flash

# 第三方部署
pi --model my-router/deepseek-v4.1-flash

# 或使用默认模型（如果已配置）
pi
```

### 测试扩展功能

```bash
# 查看缓存统计
/cache-stats

# 进行多轮对话，观察状态栏的缓存命中率
```

### （可选）启用 pi 原生缓存续命

pi 自带成本感知的前缀缓存续命（刷新 = 重放原请求 + 1 个输出 token），但它**只对声明了缓存生命期的模型运行**，而内置 deepseek 目录没有声明 —— 对 DeepSeek 默认是关闭的。

```bash
# 先看当前模型的资格、命中数据、否决状态，以及现成片段
/cache-warm
```

把打印出的片段写进 `~/.pi/agent/models.json`（顶层必须是 `providers`；`modelOverrides` 放在对应 provider 下，键是模型 id，不含 provider；若该 provider 已在文件中定义，把 `modelOverrides` **合并**进已有 provider 配置块即可，不要整段覆盖）：

```json
{
  "providers": {
    "deepseek": {
      "modelOverrides": {
        "deepseek-flash": { "promptCache": { "short": 3600 } }
      }
    }
  }
}
```

`3600` 是保守端：官方只说“长时间不用的缓存会自动清空”，未公布精确 TTL（社区实测数小时至数日）。启用后跑几轮真实对话，再用 `/cache-stats` 确认命中真的在增长；如果这个部署的缓存根本不复用（自建副本 / router 扇出），扩展会在连续数轮零命中后自动否决续命，不会一直付费。

> 续命开关本身是 pi 的设置：`cacheWarming: "off" | "streaming" | "idle"`，默认 `streaming`。注意 pi 1.10 的安全上限：刷新在 90% TTL 时触发（`3600s` → 54 分钟），超过 `idle` 模式 30 分钟安全上限（切入空闲会立刻停止），`streaming` 模式（60 分钟上限）也仅在单轮持续 54–60 分钟且预期节省 ≥ `$0.05` 时才可能触发。

## 卸载扩展

### 使用 `pi remove` 命令

```bash
# 卸载全局扩展
pi remove ./pi-deepseek-cache

# 卸载项目级扩展
pi remove ./pi-deepseek-cache --local
```

### 手动卸载

```bash
# 删除全局扩展
rm -rf ~/.pi/agent/extensions/deepseek-cache

# 删除项目级扩展
rm -rf .pi/extensions/deepseek-cache
```

### 修改 settings.json

从 `extensions` 数组中移除扩展路径。

## 故障排查

### 问题 1: 扩展未加载

```bash
# 检查扩展目录
ls -la ~/.pi/agent/extensions/

# 检查扩展文件
cat ~/.pi/agent/extensions/deepseek-cache/index.ts | head -10

# 启动 pi 并查看错误信息
pi --verbose
```

### 问题 2: 命令不可用

```bash
# 检查扩展是否加载
pi --extension ./pi-deepseek-cache/index.ts --print "/cache-stats"
```

### 问题 3: API Key / 模型不可用

```bash
# 检查 DeepSeek API Key 是否设置（仅官方 provider 需要）
echo $DEEPSEEK_API_KEY

# 检查 pi 是否真的看得到该模型
pi --list-models | grep -i deepseek
```

> 第三方部署报这类错时，先查 `~/.pi/agent/models.json` 里的 `baseUrl` / `apiKey` / `models[].id` 是否与端点一致，而不是查 DeepSeek 的 Key。

## 相关文档

- [README.md](README.md) - 扩展说明
- [TESTING.md](TESTING.md) - 测试文档
- [NEXT-STEPS.md](NEXT-STEPS.md) - 下一步操作
