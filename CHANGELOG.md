# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

---


- 目录语义改为三级：租户 → 类别 → 交付单元——`quanttide-tech/` 是租户，`qtclass/` 是类别（原称工作区），`vibe-coding/` 是交付单元（原单篇两档文档收进该单元）；README 与类别页同步
- `quanttide-tech/qtclass/` 改成宣传片工作区：README 改为《量潮课堂宣传片》，新增 `vibe-coding.md`（编程课故事与叙事法的制作提纲，2026-12-06 课堂讨论整理，只写思路不写参数；认知类原则已提出，本档只留执行层）
- `quanttide-tech/qtclass/vibe-coding/` 拆成两份：`brief.md`（创意简报：立意、受众、素材边界、验收）与 `treatment.md`（导演阐述：结构、每段拍什么、画面与声音取向），原单篇 `vibe-coding.md` 删除
- 移出 `quanttide-founder/` 全目录（第一章拍摄底稿与镜号表、图稿三张与提示词 md、拍卡四篇与实拍参考 `1_2_毛巾.MOV`、重生开场图、工作区 README）至 quanttide-profile-of-drama-production——影视制作档案归 drama 领域，本仓只留 `quanttide-tech/qtclass/`
- 新增 `quanttide-tech/qtclass/`：量潮科技租户开仓，qtclass 记录量潮课堂的日常故事；README 租户约定同步

- 移出 `plays/`、`scripts/`、`images/`、`shots/`（职场言情两章剧本、分镜、概念图、镜头）至 quanttide-profile-of-drama-production——影视制作档案归 drama 领域，`images/` 更名 `concepts/`（对齐分镜脚本的「概念图」叫法）
- 移出 `panels/`（`1_咖啡厅重逢`、`2_雨夜未眠` 各四页分格）至 quanttide-comic-of-founder——漫画作品归创始人漫画作品仓
- 编号命名规则定稿：`章_场_镜_名字` 对齐剧本——images 三张改 `1_2_3/6/9_*`，拍卡拆为场 2-镜 5~8 一镜一档，实拍参考改场级 `1_2_毛巾.MOV`，剧本补场 2 镜号表（十镜，只增不改），租户约定入规则

- 新增 `urban-romance/scripts/1_咖啡厅重逢.md`：第一章剧本，影视行业编号——场号全文连续、场次头「内/外景 地点 时间（天气）」、对白用角色名；`videos` 拍卡镜号改「场-镜」（场 2-镜 1~4）与剧本互链；租户约定补 `scripts/`

- `videos/1_毛巾.md` 改名 `videos/1_2_越界的毛巾.md`（与 images 对齐），内容按拍卡重写：四拍各带时长/帧数、在场清单、镜头、验收句；一镜到底改按拍拆开跑再拼

- 租户下分工作区：`quanttide-founder/workplace-romance/`（职场言情）、`quanttide-founder/rebirth-romance/`（重生言情）；README 租户约定同步

- `workplace-romance/` 更名 `urban-romance/`（都市言情）；素材归位：重生开头图入 `rebirth-romance/images/`，其余图片与视频入 `urban-romance/`；租户约定同步

- 中文名回「职场言情」（内部代号不改）：`urban-romance/` 仅英文对齐类型 urban，README 约定与工作区说明同步

## [Unreleased]

- 初始化：量潮创意工作档案仓，含租户目录约定（README）；迁入 `quanttide-founder/` 素材（images、videos，自 quanttide-founder context）
