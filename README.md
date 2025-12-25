# 视频帧提取工具

一个完全免费、无需上传的纯前端视频帧提取工具。支持手机和电脑使用。

## 功能特性

- 🎬 **纯本地处理** - 视频无需上传到服务器，直接在浏览器中处理
- 📱 **手机电脑通用** - 完全支持iOS、Android、Windows、Mac
- 🎯 **四种提取模式**
  - 随机封面：随机提取一帧
  - 定时提取：在指定时间点提取
  - 间隔提取：按固定时间间隔连续提取
  - 数量提取：指定数量，自动均匀分布
- 📂 **完整文件系统访问** - 浏览手机任何文件夹（百度网盘、下载、相册等）
- 📥 **批量处理** - 同时选择多个视频，批量提取
- ⚡ **快速下载** - 提取的图片可直接下载到本地

## 快速开始

### 方式1：GitHub Pages部署（推荐，完全免费）

#### 步骤1：创建GitHub仓库
1. 访问 [GitHub](https://github.com/new)
2. 创建新仓库，命名为 `video-frame-extractor`
3. 不勾选"Add a README"（我们会自己添加）

#### 步骤2：克隆仓库到本地
```bash
git clone https://github.com/你的用户名/video-frame-extractor.git
cd video-frame-extractor
```

#### 步骤3：复制文件
下载此项目的 `index.html` 和 `README.md` 文件，放入本地仓库目录。

#### 步骤4：提交和推送
```bash
git add .
git commit -m "Add video frame extractor tool"
git push origin main
```

#### 步骤5：启用GitHub Pages
1. 进入仓库的 Settings
2. 左侧菜单找到 "Pages"
3. "Build and deployment" 中，Source 选择 "Deploy from a branch"
4. Branch 选择 "main"，folder 选择 "/(root)"
5. 点击 Save

#### 步骤6：访问你的网站
等待1-2分钟，然后访问：
```
https://你的用户名.github.io/video-frame-extractor/
```

### 方式2：本地使用（无需网络）

直接在浏览器中打开 `index.html` 文件：
- **Windows**：右键点击 index.html → 用浏览器打开
- **Mac**：右键点击 index.html → 打开方式 → 选择浏览器
- **手机**：将 index.html 传到手机，用浏览器打开

## 使用指南

### 在手机上使用

1. 打开网站链接（或本地 HTML 文件）
2. 点击 **"浏览文件系统"** 按钮
3. 在弹出的文件管理器中选择视频文件
4. 选择提取模式（随机、定时、间隔、数量）
5. 点击相应按钮提取
6. 下载提取的图片

### 在电脑上使用

1. 打开网站
2. 点击上传区域或拖拽视频文件
3. 选择提取模式
4. 点击按钮提取
5. 下载图片

## 常见问题

### 视频无法识别？
- **最佳格式**：MP4 with H.264 编码
- **不支持**：H.265 编码（某些新手机视频可能使用H.265）
- **解决方案**：用视频转换工具重新编码为 H.264 MP4 格式

### 如何找到手机上的文件？
点击 **"如何访问文件夹"** 按钮，查看详细教程：
- iOS 用户：文件 App → 浏览 → iCloud 或本地存储
- Android 用户：直接浏览手机存储，查找应用文件夹

### 我的视频会被上传到服务器吗？
**不会！** 所有处理完全在本地浏览器进行，视频不会离开你的设备。

### 这个工具永久免费吗？
**是的！** 这是完全开源的，GitHub Pages托管是永久免费的。

## 技术栈

- 纯 HTML5 + JavaScript（无依赖）
- HTML5 Video API（视频解码）
- Canvas API（帧提取）
- File API（文件访问）

## 二次开发

这是完全开源的项目，你可以自由修改和部署。

### 自定义样式

编辑 `index.html` 中的 `<style>` 部分来改变外观：
```html
<style>
    body {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        /* 改这里的颜色 */
    }
</style>
```

### 修改文案

搜索并替换 HTML 中的中文文案，例如：
- 按钮文本
- 提示信息
- 标题等

## 许可证

MIT License - 自由使用和修改

## 反馈和贡献

如有问题或建议，欢迎提出 Issue 或 Pull Request！

---

**享受快速、免费、本地化的视频帧提取体验！** 🎉
