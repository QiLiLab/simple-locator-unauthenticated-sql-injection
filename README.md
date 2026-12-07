# Unauthenticated SQL Injection in Simple Locator for WordPress

[中文报告](README.zh-CN.md) · [Redacted proof of concept](POC.md) · [Single-target reproduction script](repro.py)

**Discovery date:** 2026-12-04  
**Affected product:** Simple Locator for WordPress, versions 2.0.2 through 2.0.4  
**Vulnerability type:** Unauthenticated SQL injection (CWE-89)  
**Status:** 0Day<br>
**Fixed version:** None identified in the source report

## Summary

Simple Locator is a WordPress location-search plugin developed by Kyle Phillips. Its public `/simplelocator/v2/search/` REST route passes the request's `taxfilter` array into `LocationSearch::taxonomyJoins()`. That method joins the supplied term IDs with commas and inserts them directly into a SQL `IN (...)` clause. It does not convert the IDs to integers or use a prepared query for this clause. An unauthenticated caller can therefore manipulate the resulting SQL. The documented UNION response retrieved database metadata through the location-search response.

## Affected versions and status

Versions **2.0.2–2.0.4** are affected. The public REST search route was introduced in 2.0.2. The [WordPress plugin page](https://wordpress.org/plugins/simple-locator/) and [upstream `readme.txt`](https://github.com/kylephillips/simple-locator/blob/main/readme.txt) list version 2.0.4. No fixed version was identified.

Deployment conditions: the plugin is enabled and the site's WordPress REST API is reachable. Both `/wp-json/simplelocator/v2/search/` and `/?rest_route=/simplelocator/v2/search/` can expose the route, depending on permalink configuration.

## Root cause and code references

1. [`RegisterApiEndpoints.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/WPData/RegisterApiEndpoints.php) registers the GET search route with `permission_callback => __return_true` and forwards parsed query parameters to `APILocationSearch`.
2. [`APILocationSearch.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Listeners/APILocationSearch.php) passes those parameters to the search service.
3. [`LocationSearchValidator.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Services/LocationSearch/LocationSearchValidator.php) returns early when `allow_empty_address=true`.
4. [`LocationSearch.php`](https://github.com/kylephillips/simple-locator/blob/4067378d7619e606772b5c43a7288bd6d5914d2e/app/Services/LocationSearch/LocationSearch.php) copies `taxfilter` into `$this->data['taxonomies']`; `taxonomyJoins()` then concatenates `implode(',', $ids)` into `term_taxonomy_id IN (...)` and adds that string to the SQL query.

The vulnerable operation is:

```php
$sql .= "\nJOIN " . $this->query_data['term_relationship_table'] . " AS `$taxonomy_name` ON `$taxonomy_name`.object_id = p.ID AND `$taxonomy_name`.term_taxonomy_id IN (" . implode(',', $ids) . ")\n";
```

## Evidence recorded in the source report

The documented unauthenticated UNION response placed the database name, version, account, data directory, and table names in `results[0].title`. The report also records ten black-box examples and a separate asset-search result of at least ten distinct matching IP addresses. The [PoC](POC.md) shows a marker-based request; [repro.py](repro.py) checks a single URL supplied by the operator.

The demonstrated impact is **unauthorized database read access**. The documented response exposed database metadata through the public search endpoint.

## Remediation

- Until a fix is available, block requests to the affected search route that carry `taxfilter` array parameters, or disable the plugin.
- In `LocationSearch::taxonomyJoins()`, validate each term ID as an integer before constructing the `IN` list; accept only registered taxonomy identifiers.
- Validate REST parameters strictly and construct SQL with safe parameterization, such as `$wpdb->prepare()`, where applicable. Rate limiting can reduce automated abuse but does not correct the injection.

