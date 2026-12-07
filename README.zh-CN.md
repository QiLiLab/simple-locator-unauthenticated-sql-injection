# Simple Locator 插件匿名 SQL 注入漏洞

[English report](README.md) · [脱敏 PoC](POC.md) · [单目标复现脚本](repro.py)

**发现时间：**2026-12-04  
**受影响版本：**WordPress Simple Locator 2.0.2–2.0.4  
**技术类型：**匿名 SQL 注入（CWE-89）  
**修复版本：**原报告撰写时暂无

本公开版对原报告中的第三方域名、IP 地址、数据库标识、账号和响应内容做了脱敏。原始 DOCX、原始 PoC、批量测绘脚本及截图仅保存在本地，未放入仓库。

## 漏洞描述

Simple Locator 是 Kyle Phillips 开发的 WordPress 地理位置检索插件，通过短代码为文章类型提供地图、门店和网点检索。插件的前台 REST 搜索接口 `/simplelocator/v2/search/` 可匿名访问。后端处理分类过滤条件时，`LocationSearch::taxonomyJoins()` 未将 `taxfilter` 中的 term ID 转为整数，而是直接把它们拼接进 SQL 的 `JOIN ... IN (...)` 子句。匿名请求可借此进行 UNION 注入，并通过搜索响应读取数据库名、版本、当前数据库账号、数据目录和表名；在相应数据库权限下，还可能读取 WordPress 用户名、邮箱等数据。

## 危害与触发条件

攻击不需要站点账号、管理员操作或页面交互。目标需启用 2.0.2–2.0.4 版本的插件，且 WordPress REST API 可访问。接口路径可为 `/wp-json/simplelocator/v2/search/` 或 `/?rest_route=/simplelocator/v2/search/`；请求中携带 `allow_empty_address=true` 和 `taxfilter` 数组参数。

原报告记录的实测数据库账号均为普通站点账号，不具备 `FILE` 或 `SUPER` 权限。因此实测危害为未经授权读取数据库内容；如果其他站点使用权限更高的数据库账号，存在进一步写文件的条件，但原报告没有证明代码执行。

## 受影响版本与状态

原报告确定受影响版本为 2.0.2–2.0.4，指出前台 REST 搜索接口自 2.0.2 引入，撰写时尚无修复版本。[WordPress 插件页](https://wordpress.org/plugins/simple-locator/)列出版本 2.0.4，并注明该插件于 2025-01-07 因安全问题关闭；[上游 `readme.txt`](https://github.com/kylephillips/simple-locator/blob/main/readme.txt)的 Stable tag 也是 2.0.4。插件页所述关闭原因并不能单独证明与本 SQL 注入是同一问题。

## 代码成因

1. [`RegisterApiEndpoints.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/WPData/RegisterApiEndpoints.php)使用 `permission_callback => __return_true` 注册 GET 搜索路由，并把查询参数传给 `APILocationSearch`。
2. [`APILocationSearch.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Listeners/APILocationSearch.php)将参数送入搜索服务。
3. [`LocationSearchValidator.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Services/LocationSearch/LocationSearchValidator.php)在 `allow_empty_address=true` 时提前返回。
4. [`LocationSearch.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Services/LocationSearch/LocationSearch.php)直接保存 `taxfilter`；`taxonomyJoins()` 用 `implode(',', $ids)` 拼接 term ID，并嵌入 `term_taxonomy_id IN (...)`。

## 复现记录

原报告记录了匿名 UNION 请求成功回显数据库元数据的响应，以及 10 个黑盒案例和至少 10 个独立匹配 IP 的资产测绘结果。公开版省略了第三方目标、数据库详情与原截图。请求结构和脱敏示例见 [POC.md](POC.md)，仅针对操作者指定目标的标记验证脚本见 [repro.py](repro.py)。

## 修复建议

- 临时方案：在 WAF 或网关拦截搜索路由中携带 `taxfilter` 数组的请求；无法修复时停用插件。
- 正式方案：在 `LocationSearch::taxonomyJoins()` 中对 term ID 做整数校验，只接受已注册分类法；对 REST 参数做严格校验，并使用安全的参数化方式拼装 SQL。限流可降低自动化滥用，但不能代替修复。

## 备注

原报告查重时列出 **CVE-2024-12501**（存储型 XSS）和 **CVE-2025-22513**（反射型 XSS），未找到该 SQL 注入的公开记录，因此在撰写时将本问题认定为 0Day。本报告涉及 `taxfilter` 参数中的 SQL 注入，与上述两个 XSS 问题不同。

