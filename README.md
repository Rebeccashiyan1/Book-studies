# 拆书仓库总目录

这个仓库按 **“一本书一个文件夹”** 的方式收录拆书 Markdown、网页展示和读书说明。根目录的 `index.html` 是书架首页；本文件是总目录。

## 书目

| 书名 | 作者 | 类型 | 入口 |
| --- | --- | --- | --- |
| [WHAT IF YOU HAD Animal Hair!?](books/what-if-you-had-animal-hair/README.md) | Sandra Markle | 少儿科普 | [Markdown](books/what-if-you-had-animal-hair/What-If-You-Had-Animal-Hair.md) · [网页展示](books/what-if-you-had-animal-hair/index.html) |
| [稻草人](books/daocaoren/README.md) | 叶圣陶 | 中国童话 | [Markdown](books/daocaoren/稻草人.md) · [网页展示](books/daocaoren/index.html) |
| [The Third Mushroom](books/the-third-mushroom/README.md) | Jennifer L. Holm | 儿童小说 | [Markdown](books/the-third-mushroom/The-Third-Mushroom.md) · [网页展示](books/the-third-mushroom/index.html) |
| [小学语文基础知识](books/xiaoxue-yuwen-jichu-zhishi/README.md) | 蔡汉湘、梁浩霖、区秉亨 | 小学语文 / 复习参考 | [Markdown](books/xiaoxue-yuwen-jichu-zhishi/小学语文基础知识.md) · [网页展示](books/xiaoxue-yuwen-jichu-zhishi/index.html) |
| [The One and Only Ivan](books/the-one-and-only-ivan/README.md) | Katherine Applegate | 儿童小说 | [Markdown](books/the-one-and-only-ivan/The-One-and-Only-Ivan.md) · [网页展示](books/the-one-and-only-ivan/index.html) |

## 目录结构

```text
README.md                      ← 总目录
index.html                     ← 书架首页
books/
├── what-if-you-had-animal-hair/
│   ├── README.md
│   ├── What-If-You-Had-Animal-Hair.md
│   └── index.html
├── daocaoren/
│   ├── README.md
│   ├── 稻草人.md
│   ├── index.html
│   └── animation.html
├── the-third-mushroom/
│   ├── README.md
│   ├── The-Third-Mushroom.md
│   └── index.html
├── xiaoxue-yuwen-jichu-zhishi/
│   ├── README.md
│   ├── 小学语文基础知识.md
│   └── index.html
└── the-one-and-only-ivan/
    ├── README.md
    ├── The-One-and-Only-Ivan.md
    └── index.html
```

## 网页展示

GitHub Pages 首页：

```text
https://rebeccashiyan1.github.io/Book-studies/
```

每本书的网页展示放在自己的文件夹里，例如：

```text
https://rebeccashiyan1.github.io/Book-studies/books/daocaoren/
```

## 以后新增一本书

1. 在 `books/` 下新建一个文件夹，例如 `books/book-slug/`。
2. 把 Markdown 全文放进去。
3. 写一个该书的 `README.md`，说明书名、作者、简介和仓库内容。
4. 如果需要网页展示，在该文件夹里放一个 `index.html`。
5. 回到根目录，更新本 `README.md` 的书目表格和 `index.html` 的书架卡片。
6. 提交并推送：

```powershell
git add .
git commit -m "Add new book: Book Title"
git -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 push origin main
```

如果不需要代理，最后一步直接用：

```powershell
git push origin main
```
