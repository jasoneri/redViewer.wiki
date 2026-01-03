
配置路径默认 `D:\Comic`  
CGS 无感适配，除设置配置路径可免去阅读此文，此文意在提供给如何使用在已有资源上

> [!Tip]
> `_本子` 这目录命名是 `切换同人志` 这功能的基础  
> `配置路径/.cgsRule.json` 是区分 配置路径 是否需要置换为 cbz 模式的基础，参考命中内容为 `{"downloaded_handle": ".cbz"}`  
> 子目录可以用命名前置 `_`(下滑线) 以规避扫描  

### 默认图片模式
```shell
.
├── rv過家家
│     ├── 第120话
│     │    ├── 01.jpg
│     │    └── 17.jpg
│     └── 第122话
│          ├── 01.jpg
│          └── 17.jpg
├── rV.db
└── _本子
      ├── [aaa](C110) I'm single
      │    ├── 01.jpg
      │    └── 22.jpg
      └── [bbb]I had multi episodes [cgs化組]
          ├── 第2话
          │    ├── 01.jpg
          │    └── 26.jpg
          └── 第3话
              ├── 01.jpg
              └── 30.jpg
```

### `.cbz` 模式
```shell
.
├── rv過家家
│   ├── 第157话.cbz
│   └── 第158话.cbz
├── rV.db
└── _本子
    ├── [bbb]I had multi episodes [cgs化組]
    │    ├── 第10话.cbz
    │    ├── 第8话.cbz
    │    └── 第9话.cbz
    └── [aaa](C110) I'm single
        └── [aaa](C110) I'm single.cbz
```