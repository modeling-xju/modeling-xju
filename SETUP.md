# modeling-xju · GitHub Profile README 使用指南

这是为 **modeling-xju/modeling-xju** 定制的一套像素×二次元风格 GitHub 个人主页，基于 `PIXEL DREAMSCAPE` 视觉方案。所有内容已按你的账号与现有仓库填好；下面说明如何上线、修改与个性化。

## 目录结构

```
modeling-xju/
├─ README.md                      # 主页正文（GitHub 只读取仓库根目录的 README）
├─ SETUP.md                       # 本指南（可保留在仓库里，也可删）
├─ assets/
│  ├─ banner.svg                  # 头图：像素夜景 + 猫猫（纯 SVG + CSS 动画）
│  └─ footer.svg                  # 页脚：星空 + 音频波形
└─ .github/
   └─ workflows/
      └─ snake.yml               # 可选：用 GitHub Actions 生成贪吃蛇贡献图
```

预览文件、生成脚本放在仓库外的 `../modeling-xju-build/`，不需要上传。

## 一、上线（3 步）

仓库已经初始化好，本地也已提交；只差推送到 GitHub：

```powershell
cd modeling-xju
git remote -v          # 应为 https://github.com/modeling-xju/modeling-xju.git
git push -u origin main
```

首次推送如果提示认证失败，先运行 `gh auth login`（选 GitHub.com → HTTPS → 浏览器登录），或配置 GitHub Personal Access Token / Git Credential Manager 后再推。

> 要求：仓库 **public**，且仓库名与用户名同为 `modeling-xju`（你的仓库已满足），推送后访问 https://github.com/modeling-xju 即可看到主页。
> 如果不想公开 `SETUP.md`，推送前 `git rm --cached SETUP.md` 并从目录删除即可，README 不依赖它。

## 二、个性化速查

| 想改什么 | 去哪改 |
| :--- | :--- |
| 头图问候语 / 副标题 / 终端台词 | `assets/banner.svg` 第 571–574 行的 4 个 `<text>`（位于 `<g font-family=...>` 内），同时改第 1–2 行的 `aria-label` 与 `<title>` |
| 打字动画三行文字 | `README.md` 第 17 行 `readme-typing-svg` 的 `lines=` 参数（`;` 分隔三行，空格用 `+`） |
| 信息卡片（名字/角色/方向/座右铭） | `README.md` 的 `yaml` 代码块 |
| 技能图标 | `README.md` 的 `skillicons.dev/icons?i=...` 列表（逗号分隔，可用 `perline` 控制每行数量） |
| 项目表 | `README.md` 的「项目星系」表格（当前 4 行对应你的 4 个仓库） |
| 正在做的事 | `README.md` 的「正在点亮 · Currently」列表 |
| 社交徽章 | `README.md` 顶部 `<p align="center">` 里的 5 个徽章（当前指向 GitHub / 仓库列表 / 三个项目仓库） |
| 贪吃蛇颜色 | `.github/workflows/snake.yml` 的 `outputs`：`color_snake` 蛇身颜色、`color_dots` 恰好 5 个颜色（`#` 直接写） |
| 配色（头图/页脚） | `../modeling-xju-build/generate_art.py` 顶部色板：`SKY_TOP #070B1A`、`SKY_MID #101532`、`SKY_BOT #2A1B4D`、`PINK #FF7BC5`、`PURPLE #B388FF`、`CYAN #5DE4FF`、`MINT #7CFFCB`、`YELLOW #FFD166` |

改头图/页脚后重新生成：

```powershell
cd ..\modeling-xju-build
python .\generate_art.py
```

生成脚本只依赖 Python 标准库。

> 提示：当前内容中 `role`、`focus`、`learning`、项目简介与「Currently」是根据账号信息和现有仓库推断填写的，换成你自己的真实表述即可。

## 三、可选：开启贪吃蛇贡献图

`.github/workflows/snake.yml` 已就绪（每天 UTC 03:17 定时运行，也支持手动触发）：

1. 推送到 GitHub 后，打开仓库 **Actions** 页，允许工作流运行。
2. 选 `Generate contribution snake` → **Run workflow**。
3. 等运行完成，仓库会多出一个 `output` 分支（含 `snake.svg` / `snake-dark.svg`）。
4. 把 `README.md` 里「正在点亮」下方包住 `<p>...</p>` 的两行注释（`<!--` 与 `-->`）删掉，提交后刷新主页即可看到蛇。
5. 若 Actions 推送失败：**Settings → Actions → General → Workflow permissions** 选 **Read and write permissions** 并保存。工作流里已声明 `permissions: contents: write`。

贡献太少时蛇会很小，等提交记录多起来会更明显。

## 四、本地预览

```powershell
cd ..\modeling-xju-build
node .\generate_preview.mjs dark    # 生成 preview.html 与 readme_dark.png
node .\generate_preview.mjs light   # 生成 preview-light.html 与 readme_light.png
```

预览脚本用 `marked` + `github-markdown-css` 还原 GitHub 的 Markdown 样式，并加载真实卡片；需要 Chrome（路径在脚本内）。生成的 `preview*.html`/截图留在 `modeling-xju-build/`，不要上传到仓库。

## 五、第三方服务说明

| 用途 | 服务 | 备注 |
| :--- | :--- | :--- |
| 打字动画 | readme-typing-svg.demolab.com | 稳定 |
| 徽章 | img.shields.io | 稳定 |
| 技能图标 | skillicons.dev | 稳定 |
| 统计 / 语言 | github-readme-stats.vercel.app | 公共实例；不要加 `include_all_commits=true`（实测会报错），`count_private` 需自托管 |
| 连续贡献 | streak-stats.demolab.com | 稳定 |
| 总览曲线 | github-profile-summary-cards.vercel.app | 稳定 |
| 贪吃蛇 | Platane/snk/svg-only@v3 | 可选 |

未采用：`github-readme-activity-graph.vercel.app`、`github-profile-trophy.vercel.app`（当前返回 402），以及 `komarev.com` 计数器（超时）。

## 六、注意事项

- GitHub 个人主页只显示与用户名同名的仓库根目录 `README.md`，所以请不要改仓库名；若是 Organization 则需使用 `.github` 仓库。
- 头图/页脚是 SVG 内嵌 CSS 动画，在 GitHub 上可播放；如果浏览器或代理屏蔽了动画，会退化为静态画面。
- 新的 SVG 名字较长（`MODELING-XJU`），头图标题字号已调小到 38px；若更换更长的名字，同步减小 `<text>` 的 `font-size` 或 `letter-spacing`。
- 第三方卡片依赖外部服务；若某天图片裂开，多为服务临时波动，稍后刷新或减少卡片数量即可。
- 修改后记得 `git add` / `git commit` / `git push`，GitHub 缓存可能需要一两分钟刷新。

## 七、上线检查清单

- [ ] 仓库为 public 且名称为 `modeling-xju`（当前满足；组织账号则需 `.github` 仓库）
- [ ] 已执行 `git push -u origin main`
- [ ] 打开 https://github.com/modeling-xju 检查头图、打字动画、徽章、技能图标
- [ ] 检查统计卡片是否显示（新账号贡献少属正常）
- [ ] 需要时启用贪吃蛇工作流并删掉 README 中对应注释
- [ ] 按真实情况修改 About Me 与「Currently」
