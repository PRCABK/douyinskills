---
name: Douyin Automated Article Publishing (OpenClaw)
description: A native OpenClaw skill to automatically publish articles (图文) or videos to Douyin using the OpenClaw browser automation tool.
---

# Douyin Automated Article Publishing

This skill enables the OpenClaw agent to directly automate the publication of content to the Douyin Creator Platform (抖音创作服务平台) via natural language instructions instructing OpenClaw's built-in browser tool.

## Context & Prerequisites
- **Framework**: OpenClaw native browser tool (`openclaw browser`).
- **Target Site**: `https://creator.douyin.com/`
- **Login Status**: The agent using this skill must pause for the user to scan the QR code if the active session is expired or not logged in.

## How to use this skill
When the user asks you to publish an article or video to Douyin, follow these steps exactly using your built-in browser tool:

1. **Information Verification**
   Ensure you have from the user:
   - **Type**: Article (图文) or Video (视频).
   - **Title**: the post title.
   - **Content**: text and hashtags.
   - **Media Files**: Absolute local paths to the media. Verify the paths.

2. **Open the Browser**
   - Head to `https://creator.douyin.com/`

3. **Login Check**
   - Check if the page is asking for a login (e.g., displaying a QR Code or a login pane).
   - If login is required, PAUSE and ASK the user to scan the QR code. DO NOT proceed until the user confirms they have logged in.

4. **Navigate to Publishing Area**
   - For an **Article (图文)**, click the "发布图文" button.
   - For a **Video (视频)**, click the "发布视频" button.

5. **Upload Media & Fill Data**
   - Upload the provided local media files to the designated upload area.
   - Type the provided **Title** into the title input field.
   - Type the provided **Content** (and hashtags) into the description/content textarea.

6. **Publish**
   - Wait for the media upload progress indicator to finish.
   - Click the "发布" (Publish) button.
   - Report success back to the user once the "Publish successful" confirmation appears on the screen.

## Troubleshooting & Best Practices (基于实践经验)

### 1. 图片上传路径问题
- **问题**: 浏览器上传工具限制只能使用特定目录（如 `C:\Users\Administrator\AppData\Local\Temp\openclaw\uploads`）
- **解决方案**: 
  1. 先检查图片是否在允许的路径内
  2. 如果不在，使用以下命令复制文件：
  ```powershell
  $uploads = "C:\Users\Administrator\AppData\Local\Temp\openclaw\uploads"
  New-Item -ItemType Directory -Force -Path $uploads
  Copy-Item "原始路径" -Destination "$uploads\文件名"
  ```

### 2. 抖音页面导航流程
- **推荐流程**:
  1. `https://creator.douyin.com/creator-micro/home` - 首页
  2. 点击"发布图文"按钮（ref通常包含"e1333"或类似标识）
  3. 如果直接跳到 `https://creator.douyin.com/creator-micro/content/upload?default-tab=3`，点击"上传图文"按钮
  4. 最终到达 `https://creator.douyin.com/creator-micro/content/post/image?default-tab=3&enter_from=publish_page&media_type=image&type=new`

### 3. 文案输入框定位技巧
- **常规方法失败时**使用JavaScript定位：
```javascript
const desc = document.querySelector('div[placeholder*="添加作品描述"], textarea[placeholder*="添加作品描述"], div[contenteditable="true"]');
if (desc) {
  desc.focus();
  desc.textContent = "文案内容";
  desc.dispatchEvent(new Event('input', { bubbles: true }));
}
```
- 抖音的描述文本框通常是 `contenteditable="true"` 的div元素

### 4. 发布成功判断
- **成功标志**:
  1. 页面跳转到作品管理页面（显示"作品管理"标题）
  2. 出现满意度调查弹窗（"请问你对本次作品发布过程的满意度是？"）
  3. 返回"作品管理"列表页面
- **用户可能未能察觉已发布**：明确告知已跳转页面和弹窗，请用户检查

### 5. 标题输入建议
- 直接点击或type到标题输入框（ref通常为e8或包含"添加作品标题"）
- 支持直接键盘操作（Tab键导航后type）

### 6. 错误处理流程
- 如果用户反馈"没有点击发布按钮"，先检查操作记录和当前URL
- 在作品管理页面搜索最新作品确认发布状态
- 如确实未发布，重新导航到发布页面再操作

## Note to the Agent
Rely on your intelligent snapshot element referencing. If the exact button texts ("发布图文", "发布视频") change slightly due to site updates, logically infer the correct buttons designed for content publication.

**关键原则**: 每个步骤操作后检查URL变化和页面反馈，记录操作时间点，方便诊断问题。
