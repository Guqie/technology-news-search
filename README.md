# Technology News Search

实时关键词搜索 75 个技术新闻源，支持智能域名路由、自动网络适配、热度分析和中英翻译。

## 功能特点

- **75 个新闻源**：18 个中文源 + 57 个国际源
- **9 个技术领域**：前端/Web、后端、移动开发、AI/ML、DevOps、硬件、安全、操作系统、区块链
- **智能路由**：根据关键词自动检测技术领域，只搜索相关源
- **网络适配**：自动检测网络环境（全球 vs 仅中国），智能切换源
- **热度排名**：基于多源出现、时效性、关键词相关性计算热度分数
- **中英翻译**：自动将英文内容翻译成中文

## 快速开始

### 基本搜索

```bash
bash scripts/search-news.sh "Electron" --limit 15
```

### 搜索所有源（禁用智能路由）

```bash
bash scripts/search-news.sh "AI" --all-sources
```

### 自定义每个源的文章数量

```bash
bash scripts/search-news.sh "Docker" --max-per-source 10
```

## 支持的技术领域

1. **Frontend/Web**: React, Vue, Angular, Electron, JavaScript, TypeScript
2. **Backend**: Python, Go, Java, Rust, Node.js, MySQL, PostgreSQL, MongoDB, Redis
3. **Mobile**: Android, iOS, Flutter, React Native
4. **AI/ML**: AI, ChatGPT, LLM, OpenAI, Machine Learning, PyTorch, TensorFlow
5. **DevOps**: Docker, Kubernetes, CI/CD, AWS, Azure, GCP
6. **Hardware**: Arduino, Raspberry Pi, IoT, ESP32
7. **Security**: Security, Vulnerability, CVE, Encryption
8. **OS**: Linux, Windows, macOS, Kernel
9. **Blockchain**: Ethereum, Bitcoin, Web3, Smart Contract

## 新闻源

### 国际源 (57)
- TechCrunch, The Verge, Wired, Ars Technica, MIT Technology Review
- Hacker News, Reddit (多个技术子版块)
- Dev.to (多个技术标签)
- 官方博客：React, Vue, Node.js, Docker, Kubernetes 等

### 中文源 (18)
- 36氪, 虎嗅, IT之家, 机器之心, 量子位, 钛媒体
- 掘金, InfoQ中文站, 开源中国, 博客园, SegmentFault, V2EX
- 极客公园, 爱范儿, PingWest品玩, 少数派, 雷锋网, 阿里云开发者

## 热度评分系统

热度分数 (0-100) 综合多个因素：

- **多源奖励**：每个重复源 +20 分
- **时效性**：
  - 24小时内：+40 分
  - 24-48小时：+28 分
  - 48-72小时：+16 分
  - 72小时以上：+8 分
- **关键词匹配**：
  - 标题完全匹配：+30 分
  - 标题部分匹配：+15 分
  - 摘要匹配：+5 分
- **社区参与度**：
  - HN 积分：每 10 分 +1（最高 +20）
  - Reddit 点赞：每 10 个 +1（最高 +20）
- **官方源奖励**：+10 分
- **基础分**：20 分

## 输出格式

搜索结果按热度分层展示：

- 🔥 **热门新闻** (90+)：多源报道或极新鲜的热点
- 📈 **趋势新闻** (60-89)：中等热度或较新的故事
- 📰 **相关新闻** (<60)：其他相关匹配

## 配置

新闻源配置文件：`references/sources.json`

启用/禁用源：编辑 JSON 文件，设置 `"enabled": true/false`

## 依赖

- Node.js (用于运行搜索脚本)
- Bash (用于执行 shell 脚本)

## 许可证

MIT License

## 致谢

本项目最初是 [LobsterAI](https://github.com/netease-youdao/LobsterAI) 项目的一个技能模块。
