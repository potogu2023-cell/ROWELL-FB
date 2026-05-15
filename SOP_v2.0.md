# SOP: Rowell HPLC — Facebook 自动发帖双任务架构 (v2.0)

**文档版本：** v2.0  
**更新日期：** 2026-05-15  
**适用对象：** 负责 Rowell FB 营销的 Manus 任务（包含“内容生产子任务”与“发布主任务”）  
**核心目标：** 通过双任务解耦架构，实现高质量的全球热点追踪、内容生产与自动化发布，建立 Rowell HPLC 的专业品牌形象并最大化互动。

---

## 目录

1. 架构概述与分工
2. 账户与凭证
3. 内容策略规范 (全球热点 + 互动导向)
4. 子任务：内容生产 SOP
5. 主任务：图片生成与发布 SOP

---

## 第一章：架构概述与分工

为提高执行效率和内容质量，Rowell FB 自动化发帖升级为**“双 Manus 任务协作”**架构。数据通过 GitHub 公开仓库进行中转。

### 1.1 任务分工

| 任务角色 | 核心职责 | 输出物 |
| :--- | :--- | :--- |
| **内容生产子任务** | 搜索全球热点、提取 Rowell 官网文章、生成帖子文案及生图提示词 (Prompt)、将数据上传至 GitHub | `posts_YYYYMMDD.json` (位于 GitHub 仓库) |
| **发布主任务** | 从 GitHub 读取 JSON 数据、根据 Prompt 生成配图、登录 FB 账号并完成发布 | Facebook 线上帖子、每日执行报告 |

### 1.2 数据中转站 (GitHub 共享服务器)

- **仓库地址：** `https://github.com/potogu2023-cell/ROWELL-FB`
- **文件路径规律：** `posts/YYYY/MM/posts_YYYYMMDD.json`
- **Raw URL 规律：** `https://raw.githubusercontent.com/potogu2023-cell/ROWELL-FB/main/posts/YYYY/MM/posts_YYYYMMDD.json`

---

## 第二章：账户与凭证

### 2.1 Facebook 账户 (主任务使用)

| 字段 | 信息 |
| :--- | :--- |
| 登录邮箱 | `potoyou@163.com` |
| 登录密码 | `mina951357` |
| 管理界面入口 | `https://www.facebook.com/professional_dashboard/` |

### 2.2 GitHub 账户 (子任务使用)

子任务需要向 GitHub 推送 JSON 文件，需在环境中配置 Git：
```bash
git config --global user.email "potogu@163.com"
git config --global user.name "Rowell HPLC Bot"
```
*(注：推送需使用具有写权限的 GitHub Token，建议通过 `gh auth login` 或在 Git Remote URL 中包含 Token 进行配置)*

### 2.3 Rowell HPLC 官网 (子任务使用)

- **官网地址：** `https://www.rowellhplc.com`
- **文章列表页：** `https://www.rowellhplc.com/learning-center`

---

## 第三章：内容策略规范 (全球热点 + 互动导向)

子任务在生成文案时，必须严格遵守以下策略：

### 3.1 热点新闻搜索范围 (最高优先级)

- **区域限制：** 搜索**全球**（除中国大陆以外）的国家和地区。
- **主题方向：** 色谱分析行业相关、食品安全危机、药品质量召回、环境污染事件、WHO/FDA 等权威机构重大公告。
- **目的：** 利用涉及面最广、热度最高的话题，最大化吸引眼球。结合 Rowell 的产品特点，提出专业见解。

### 3.2 互动优先 (Interaction First)

- 每篇帖子**必须**以一个明确的 Call-to-Action (CTA) 结尾。
- 例如：提出问题、发起投票、鼓励分享经验。

### 3.3 品牌定位

- Rowell HPLC 的身份是**专业色谱耗材经销商**（代理 Agilent, Waters, Shimadzu 等品牌）。
- 文案语气应为对话式、社群感，降低技术门槛。

---

## 第四章：子任务 (内容生产) SOP

**子任务的唯一目标是生成包含文案和配图 Prompt 的 JSON 文件，并推送到 GitHub。**

### 步骤 1：获取与去重
1. 从 `https://www.rowellhplc.com/learning-center` 获取文章列表。
2. 读取 GitHub 仓库中的 `published/published_articles.json`，排除已发布的文章，选取 3 篇新文章。

### 步骤 2：搜索全球热点
搜索当日全球（除中国大陆外）与色谱/检测相关的热度最高的新闻事件。

### 步骤 3：生成 JSON 内容
使用 GPT 模型（如 `gpt-4.1-mini`）生成 4 篇帖子（3篇官网文章 + 1篇热点），必须包含：
- `text`: 完整帖子文案（含 Emoji、Hashtags 和 CTA）。
- `image_prompt`: 英文配图提示词（**注意：子任务不生成图片，只生成 Prompt**，Prompt 应描述专业的 HPLC 实验室场景，避免生物学标志如 DNA）。

**JSON 格式规范：**
```json
{
  "date": "YYYY-MM-DD",
  "generated_by": "comet_subtask",
  "posts": [
    {
      "id": 1,
      "type": "article",
      "text": "...",
      "image_prompt": "...",
      "article_url": "..."
    },
    {
      "id": 4,
      "type": "hot_topic",
      "text": "...",
      "image_prompt": "...",
      "hot_topic_title": "..."
    }
  ]
}
```

### 步骤 4：上传至 GitHub
1. 克隆 `https://github.com/potogu2023-cell/ROWELL-FB.git`。
2. 将生成的 JSON 保存至 `posts/YYYY/MM/posts_YYYYMMDD.json`。
3. Commit 并 Push 到 main 分支。
4. **输出 Raw URL 给人工：** `https://raw.githubusercontent.com/potogu2023-cell/ROWELL-FB/main/posts/YYYY/MM/posts_YYYYMMDD.json`

---

## 第五章：主任务 (图片生成与发布) SOP

**主任务接收人工提供的 URL，负责最终的视觉呈现与平台发布。**

### 步骤 1：读取 JSON 数据
使用 `requests.get(url)` 读取人工提供的 Raw URL，解析出 4 篇帖子的 `text` 和 `image_prompt`。

### 步骤 2：生成配图
使用 `generate` 工具，根据 JSON 中的 `image_prompt`，依次为 4 篇帖子生成高质量的图片。

### 步骤 3：发布至 Facebook
1. 登录 Facebook（如需）。
2. 导航至 `https://www.facebook.com/professional_dashboard/`。
3. 依次创建帖子，填入 `text` 并上传生成的图片，完成发布。

### 步骤 4：更新发布记录
1. 更新 GitHub 仓库中的 `published/published_articles.json`。
2. 将更新后的记录 Push 回 GitHub，防止未来重复发布。
3. 向用户汇报今日发布结果。
