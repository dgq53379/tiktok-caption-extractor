# TikTok Caption Extractor

## 描述
从抖音/TikTok视频链接中提取文案、标签、音乐、用户信息等数据。支持批量处理和多种输出格式。

## 功能
- 📱 从抖音链接提取文案内容
- 🏷️ 自动识别话题标签
- 🎵 提取背景音乐信息
- 👤 获取用户信息
- 📊 统计数据提取
- 💾 支持保存到文件

## 使用方法

```javascript
// 单个链接提取
const result = await skill.extract_from_url({
  url: "https://v.douyin.com/xxxxxx"
});

// 批量提取
const results = await skill.batch_extract({
  urls: ["链接1", "链接2", "链接3"]
});

// 提取标签
const tags = await skill.extractHashtags({
  text: "这是一段文字 #标签1 #标签2"
});
```

## 安装要求
- Node.js 18+
- OpenClaw 最新版本

## GitHub仓库
https://github.com/你的用户名/tiktok-caption-extractor

## 安装命令
```bash
openclaw skills install https://github.com/你的用户名/tiktok-caption-extractor.git
```
