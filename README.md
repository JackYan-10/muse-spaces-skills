# Muse Spaces Skills

这个包是我在 Muse 里搭好的几个 Space 的 Skill 包。Space 本身不能直接搬走，这个包提供的是重建它们的方法：每个 Skill 里都写清楚了这个 Space 是干什么的、怎么重建、当初搭建的原始提示词。同事装上之后，在自己的 Muse 里说一句话，就能按同样的结构搭一个空的出来，再填自己的数据。

## 包含哪些 Space

| Skill | Space | 用途 |
| --- | --- | --- |
| `automation_dashboard` | 自动化仪表盘 | 把每天跑的自动任务收在一个总控台里看 |
| `shop_tracking` | 店铺追踪 | 每天盯 TikTok 店铺的价格和销量，和昨天对比 |
| `revoiced_video_library` | 换音视频库 | 把二次剪辑过的视频收在一个库里，可播可听配音可看字幕 |
| `ecommerce_data_organizer` | 电商数据整理 | 传电商后台截图自动读数，算点击率、转化率和客单价 |
| `posting_caption_library` | 发帖文案库 | 把 TikTok 发帖文案按英文和西班牙语分开存，每条配中文翻译 |

每个 Skill 都是从空开始建的，里面没有任何真实数据、截图、客户名、订单号、GMV，也没有任何账号、密码、API Key、Token。

## 同事怎么安装

1. 克隆这个仓库：

   ```bash
   git clone https://github.com/JackYan-10/muse-spaces-skills.git
   ```

2. 把 `skills/` 下面的文件夹复制到自己电脑的 `~/workspace/custom-skills/`：

   ```bash
   cp -r muse-spaces-skills/skills/* ~/workspace/custom-skills/
   ```

   只想要其中某一个，就只复制那一个文件夹。

3. 在 Muse 里说：“用 <Skill 名字> 建一个 Space”，比如“用店铺追踪建一个 Space”。Muse 会按 Skill 里写的结构搭一个空的出来，再按提示把自己的店铺链接、视频、截图、文案发给它，让它填进去。

## 重要说明

- Space 本身不能直接搬走：每个 Space 里的数据都存在主人自己的 Muse 里，不会跟着 Skill 走。Skill 是重建它的方法，数据各自存各自的。
- 搭出来是空的：第一次搭好之后，里面没有任何记录，需要自己把店铺链接、视频、截图、文案发给 Muse，让它填进去。
- 想改样子、加功能，直接跟自己的 Muse 说就行，都是自己的，自己说了算。

## 开源协议

MIT License，见 [LICENSE](LICENSE)。
