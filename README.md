# HomePage

To use the simple homepage made by ai on my Android devices, I upload it to Github

部署：Netlify 直接发布本目录（`index.html` + `_headers`），缓存策略见 `_headers`。

## 数据格式

页面「导出备份」生成的 JSON，与 `index.html` 里内置的默认列表排版完全一致：
**一个分类一个对象块，一条网址压成一行**，字段顺序固定为 `id → name → url`。

```json
{
  "categories": [
    {
      "id": "74tke0whpsk",
      "name": "ECNU",
      "links": [
        { "id": "wqxslghkqzt", "name": "教育教学管理", "url": "https://byyt.ecnu.edu.cn/home/#/home" },
        { "id": "tl9sgbyxdua", "name": "学校官网",     "url": "https://www.ecnu.edu.cn/" }
      ]
    }
  ]
}
```

手工改动的要点：

- 改名字只动 `name`，换地址只动 `url`；整行可以复制粘贴一条新网址。
- `id` 可以整段删掉，导入时会自动补一个；分类 `id` 同理。
- 分类顺序 = 数组顺序，网址顺序 = `links` 顺序（页面也支持拖动排序）。
- 删除某个分类时，连它的整个 `{ … }` 块一起删，注意逗号只留到倒数第二个块。
- 导入时也接受更宽松的写法：顶层直接是分类数组、或直接是网址数组（归入「未分类」），
  以及 `sites` / `items` / `links` 等字段别名。
