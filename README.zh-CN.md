# Simple Locator 插件匿名 SQL 注入漏洞

[English report](README.md) · [脱敏 PoC](POC.md) · [单目标复现脚本](repro.py)

**发现时间：**2026-12-04  
**受影响版本：**WordPress Simple Locator 2.0.2–2.0.4  
**技术类型：**匿名 SQL 注入（CWE-89）  
**状态：**0Day<br>
**修复版本：**原报告撰写时暂无

## 漏洞描述

Simple Locator 是 Kyle Phillips 开发的 WordPress 地理位置检索插件，通过短代码为文章类型提供地图、门店和网点检索。插件的前台 REST 搜索接口 `/simplelocator/v2/search/` 可匿名访问。后端处理分类过滤条件时，`LocationSearch::taxonomyJoins()` 未将 `taxfilter` 中的 term ID 转为整数，而是直接把它们拼接进 SQL 的 `JOIN ... IN (...)` 子句。匿名请求可借此进行 UNION 注入，并通过搜索响应读取数据库名、版本、当前数据库账号、数据目录和表名；在相应数据库权限下，还可能读取 WordPress 用户名、邮箱等数据。

## 危害与触发条件

攻击不需要站点账号、管理员操作或页面交互。目标需启用 2.0.2–2.0.4 版本的插件，且 WordPress REST API 可访问。接口路径可为 `/wp-json/simplelocator/v2/search/` 或 `/?rest_route=/simplelocator/v2/search/`；请求中携带 `allow_empty_address=true` 和 `taxfilter` 数组参数。

实测危害为**未经授权读取数据库内容**；记录中的响应通过公开搜索接口回显了数据库元数据。

## 受影响版本与状态

受影响版本为 2.0.2–2.0.4，前台 REST 搜索接口自 2.0.2 引入。[WordPress 插件页](https://wordpress.org/plugins/simple-locator/)和[上游 `readme.txt`](https://github.com/kylephillips/simple-locator/blob/main/readme.txt)均列出版本 2.0.4。未发现修复版本。

## 代码成因

1. [`RegisterApiEndpoints.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/WPData/RegisterApiEndpoints.php)使用 `permission_callback => __return_true` 注册 GET 搜索路由，并把查询参数传给 `APILocationSearch`。
2. [`APILocationSearch.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Listeners/APILocationSearch.php)将参数送入搜索服务。
3. [`LocationSearchValidator.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Services/LocationSearch/LocationSearchValidator.php)在 `allow_empty_address=true` 时提前返回。
4. [`LocationSearch.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Services/LocationSearch/LocationSearch.php)直接保存 `taxfilter`；`taxonomyJoins()` 用 `implode(',', $ids)` 拼接 term ID，并嵌入 `term_taxonomy_id IN (...)`。

## 复现记录

匿名 UNION 请求成功回显数据库元数据。报告还记录了 10 个黑盒案例和至少 10 个独立匹配 IP 的资产测绘结果。标记验证请求见 [POC.md](POC.md)，单目标验证脚本见 [repro.py](repro.py)。

## 修复建议

- 临时方案：在 WAF 或网关拦截搜索路由中携带 `taxfilter` 数组的请求；无法修复时停用插件。
- 正式方案：在 `LocationSearch::taxonomyJoins()` 中对 term ID 做整数校验，只接受已注册分类法；对 REST 参数做严格校验，并使用安全的参数化方式拼装 SQL。限流可降低自动化滥用，但不能代替修复。

