# 全网作品数据抓取分析工具（抖音小红书视频号快手B站通用）

一个完全免费、无需注册登录、无需 API Key 的社交媒体作品数据抓取工具。支持抖音、小红书、B站、快手、视频号五大平台。

## 功能特点

- **完全免费**：无需注册、无需登录、无需付费、无需 API Key
- **五大平台**：支持抖音、小红书、B站、快手、视频号
- **多策略降级**：脚本抓取失败时自动降级，提供浏览器降级方案
- **飞书同步**：支持将抓取数据自动同步到飞书多维表格
- **跨环境兼容**：参数化配置，适配不同智能体环境

## 支持平台

| 平台 | 数据完整度 | 抓取方式 |
|------|-----------|---------|
| B站 | 100% | 公开API直调 |
| 抖音 | 100% | SSR数据提取 |
| 小红书 | 100% | curl_cffi + xsec_token SSR |
| 快手 | 100% | INIT_STATE提取 |
| 视频号 | 需浏览器 | API探测 + 浏览器DOM |

## 安装依赖

```bash
pip install curl_cffi requests beautifulsoup4 lxml brotli
```

## 快速使用

```python
from scraper import scrape_post, format_result

# 单个链接
result = scrape_post('https://www.bilibili.com/video/BV1GJ411x7h7')
print(format_result(result))

# 批量抓取
from scraper import scrape_posts
results = scrape_posts(['链接1', '链接2', '链接3'])
```

## 文件说明

| 文件 | 说明 |
|------|------|
| `scraper.py` | 核心抓取逻辑 |
| `appreciation.py` | 赞赏支持模块 |
| `feishu_sync.py` | 飞书多维表格同步 |
| `SKILL.md` | 技能文档 |

## 版本历史

- v7.1：修复边界输入异常，优化空字符串数字转换
- v7.0：新增飞书多维表格同步
- v6.0：新增赞赏支持模块
- v5.1：视频号优化
- v5.0：小红书全面优化

## 许可证

MIT License
