# MageSuite_PerformanceCategory

## Overview

- Module: `MageSuite_PerformanceCategory`
- Namespace: `MageSuite\PerformanceCategory`
- Package: `creativestyle/magesuite-performance-category`
- GitLab repo: `magesuite/performance-category`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_InventorySales`, `Magento_ConfigurableProduct` (sequenced): plugin targets
  - `Magento_InventoryIndexer`, `Magento_InventoryCatalog`, `Magento_CatalogInventory` (not sequenced; reached through `Magento_InventorySales`): stock index tables, `GetStockItemData`, `CacheCleaner`, `GetStockIdForCurrentWebsite`
  - `Smile_ElasticsuiteVirtualCategory` (not declared): target of the virtual category root cache plugin

## Summary

Collection of storefront performance tweaks for category, search and cart pages: stock data for all SKUs of a salability check (and of the whole cart during quantity validation) is preloaded with one query into a request-scoped container that `GetStockItemData` reads instead of querying per SKU, configurable children already known to be out of stock skip the salability check, Elasticsuite virtual category roots are memoized per request, and category pages with an empty product list are excluded from the full page cache.

## Features

### 1. Batched stock item data (IPET-1845, PROS-377)

- Why: listings and carts triggered one `inventory_stock_<id>` / legacy stock query per SKU (search page above 30 s, carts with many items)
- Entry (`etc/frontend/di.xml`; the first two also in `etc/graphql/di.xml`):
  - `Plugin/InventorySales/Model/AreProductsSalable/PreloadProductsStockData.php`, before `execute`, sortOrder -100: preloads all SKUs
  - `Plugin/InventoryIndexer/Model/ResourceModel/GetStockItemData/GetDataFromContainer.php`, around `execute`, sortOrder 100: returns container data, falls back to the original query
  - `Plugin/Magento/CatalogInventory/Model/Quote/Item/QuantityValidator/PreloadStockForQuote.php`, before `validate`, sortOrder 100, frontend only: preloads all quote item SKUs for the website stock once per request
  - `CacheCleaner` after `clean` plugins (sortOrder 500, 600): drop cleaned SKUs from the container and from core `GetStockItemData\CacheStorage`
- Logic:
  - `Model/Container/StockItemData.php`: shared `DataObject`, key `<sku>-<stockId>`, reset via `ResetAfterRequestInterface`
  - default stock: `cataloginventory_stock_status`, missing products from `cataloginventory_stock_item` (P2G-2063); other stocks: the MSI stock index table
  - the core plugin `inventory_catalog_get_legacy_stock_item_data_from_stock_registry` is disabled in frontend and graphql; it no longer exists in current Magento and is kept for older versions (MGS-5727)
- Gotchas:
  - SKUs are cast to strings before `sku IN (?)`; numeric SKUs otherwise match `123` and `123-1`
  - the cleaner plugins clean only the default stock key; fine for the request-scoped container, but non-default stock entries in `CacheStorage` stay
  - `PreloadStockForQuote` preloads once per plugin instance; items added later in the same request use the fallback query

### 2. Salable status of configurable children (KRG-2918)

- Entry: `Plugin/Magento/CatalogInventory/Model/ResourceModel/Stock/Status/AddQuantityColumnToSelect.php` (after `addStockDataToCollection`, sortOrder -1) and `Plugin/ConfigurableProduct/Model/Product/Type/Configurable/OptimizeSalableStatus.php` (after `getUsedProducts`, no sortOrder), frontend
- Logic:
  - adds a `quantity` column to the stock-joined collection (`qty` on the default stock, `quantity` on MSI index tables)
  - children that have `quantity` and `is_salable = 0` get `setIsSalable(0)`, so Magento does not check inventory a second time; with "Display Out of Stock Products" off they are removed from the result
- Gotchas:
  - `OptimizeSalableStatus` relies on the `quantity` column from the other plugin; without it nothing changes

### 3. Virtual category root memoization

- Entry: `Plugin/Smile/ElasticsuiteVirtualCategory/Model/VirtualCategory/Root/CacheVirtualCategoryRoot.php`, around `getVirtualCategoryRoot`, frontend, sortOrder 100
- Logic: result cached per category ID in the plugin instance for the request (null results too)

### 4. Empty categories not cached

- Entry: `Observer/ExcludeEmptyCategoryFromCache.php` on `controller_front_send_response_before`, `etc/frontend/events.xml`
- Logic: on `catalog_category_view` with a display mode other than static block, when block `category.products.list` has no loaded products, the response gets no-cache headers
- Gotchas:
  - depends on the block name `category.products.list` and on it being a `ListProduct`; a renamed or replaced listing block disables the check silently

## Known inaccuracies

- `etc/module.xml` does not sequence `Smile_ElasticsuiteVirtualCategory`, `Magento_InventoryIndexer` or `Magento_InventoryCatalog`, all used directly
- `CleanContainerDataAfterCacheClean::afterClean()` returns nothing instead of `$result` (harmless, `clean()` returns void)

## Tests

- `Test/Integration/`: `StockItemData` (in-stock / out-of-stock compared with core), `GetDataFromContainer`, `PreloadProductsStockData`, `ExcludeEmptyCategoryFromCache` (empty vs. non-empty category)
- `Test/Integration/Controller/CategoryViewCache.php` (FPC cacheability, MGS-5619) lacks the `Test` suffix in its file name, so PHPUnit does not run it
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-performance-category/Test/` (run as in `mgs-cli`)
- Not covered: quote preload, configurable salable optimisation, virtual category cache, cache cleaner plugins
