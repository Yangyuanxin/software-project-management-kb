# 软件项目管理知识库

> 执行 · 监控 · 收尾　三大过程组 × 七大知识领域

在线访问：**<https://yangyuanxin.github.io/software-project-management-kb/>**

依据中国大学 MOOC《软件项目管理》第 6—15 讲共 49 份课程讲义（838 页）系统整理的单文件图文知识库。采用单页分页式阅读：左侧目录、顶部搜索、底部翻页条，一次只显示一个页面，支持浏览器前进后退与键盘 `←` / `→` 翻页。

## 内容概览

- **10 章正文**：全景导览、项目执行、项目监控、项目成本管理、项目质量管理、项目资源管理、项目沟通管理、项目风险管理、项目采购管理、项目相关方管理、项目收尾
- **7 个附录**：公式速查、35 个过程速查表、工具与技术索引、17 组易混概念对比、12 道自测题、术语表、来源清单与勘误
- **规模**：22 幅内联 SVG 图示、35 组 ITTO、45 张表格、29 道折叠自测题

## 仓库文件

| 文件 | 说明 |
|---|---|
| `index.html` | 交互式知识库（单文件、离线可用、无外部依赖） |
| `software-project-management-kb.pdf` | A4 打印版，共 90 页（自测题答案展开） |
| `.nojekyll` | 让 GitHub Pages 直接按静态文件发布 |

## 使用方式

- **在线阅读**：打开 <https://yangyuanxin.github.io/software-project-management-kb/>
- **本地阅读**：下载 `index.html` 后双击即可，无需服务器与网络
- **打印 / 导出**：PDF 版直接下载；HTML 版右上角有「打印 / 导出 PDF」按钮

## 覆盖范围与严谨性说明

- 资料范围为第 6—15 讲；第 1—5 讲及第 6 讲第 1 节未在资料中，相关过程仅在「过程组 × 知识领域」矩阵中列出名称，未展开。
- 定义、过程清单、ITTO、公式与例题均取自所给讲义；按通用知识补充的内容以「补充」标注。
- 纯图片页无法提取文字的部分未做臆测补写，资料缺口与课件笔误集中列在附录 G。

## 更新知识库

源码位于本地 `pm-kb/parts/`，修改后按序合并为单文件 HTML：

```bash
cat pm-kb/parts/00_head.html pm-kb/parts/01_sidebar_hero_overview.html \
    pm-kb/parts/02_ch1.html pm-kb/parts/03_ch2.html pm-kb/parts/04_ch3.html \
    pm-kb/parts/05_ch4.html pm-kb/parts/06_ch5.html pm-kb/parts/07_ch6.html \
    pm-kb/parts/08_ch7.html pm-kb/parts/09_ch8.html pm-kb/parts/10_ch9.html \
    pm-kb/parts/11_ch10.html pm-kb/parts/12_appendix_footer.html \
    > index.html
```
