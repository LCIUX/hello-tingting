# 字体许可

`assets/fonts/` 里随页分发的两个子集字体：

| 文件 | 字体 | 作者 / 来源 | 许可 |
| --- | --- | --- | --- |
| `xmas-title.woff2` | Ma Shan Zheng（马善政毛笔楷书） | 马善政，via Google Fonts | SIL Open Font License 1.1 |
| `xmas-flower.woff2` | Dancing Script 600 |Impasterto（Pablo Impallari）, via Google Fonts | SIL Open Font License 1.1 |

两者均为 OFL-1.1，允许随作品再分发，条件是不得单独售卖字体本身、修改后不得使用原名、
并保留本许可声明。完整条款见 <https://openfontlicense.org/>（原文亦随上游 Google Fonts
字体包分发）。

子集化过程：`tools/subset.py` 用 fontTools 只裁出页面实际渲染到的字符
（所有拉丁字母/数字/标点 + 文案里出现的汉字），中文毛笔那支因此从 5.8MB 的 TTF 缩到 26KB。
子集里不含原字体未公开的任何额外字形数据。
