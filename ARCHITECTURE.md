# LoadUp 文档站架构

文档正文以各生产者仓库的 README 和 ARCHITECTURE 为维护入口。站点保留 Hugo/Hextra 模板、首页、导航和 Markdown 生成页。
同步器沿每个仓库的 Maven reactor 发现模块，按工件生成页面，并将接入手册及设计合并成一个阅读入口。Mermaid 代码块交给站点配置的前端渲染器。

```mermaid
flowchart LR
    subgraph Sources["并列源仓库"]
        Framework["Framework"]
        Modules["Modules"]
        Testify["Testify"]
        Pay["Pay"]
        Boot["Boot"]
    end
    Sources --> Sync["按 reactor 与仓库归属同步"]
    Sync --> Page["合并后的 Hugo 内容页"]
    Nav["手工维护首页与导航"] --> Site["Hugo / Hextra"]
    Page --> Site
    Site --> Reader["研发读者"]
```

生成页的来源标记记录仓库与模块路径。全量检查覆盖所有存在的并列仓库；清理过时页时只处理来源标记属于所选仓库的页面。限定仓库或模块时只更新目标页面，不执行删除。

站点收录 Framework、Modules、Testify、Pay 与 Boot。管理端前端不在本站生成，入口指向 [Admin 仓库](../loadup-admin/README.md)。

[维护操作](README.md)
