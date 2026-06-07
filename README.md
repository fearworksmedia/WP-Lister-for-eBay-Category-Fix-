# WP-Lister for eBay - Category Sync Fix

Replacement `EbayCategoriesModel.php` file for WP-Lister for eBay.

This patch fixes category downloading after eBay decommissioned the legacy Trading API `GetCategories()` endpoint in April 2026.

The official plugin continued to rely on the deprecated API, causing category updates to fail, resulting in an empty `wp_ebay_categories` table and missing category selections throughout the plugin.

## Installation

Replace:

```txt
/classes/model/EbayCategoriesModel.php
```

with the patched version contained in this repository.

It is recommended to back up the original file before replacing it.

---

## Background

eBay retired the legacy Trading API category endpoint:

```txt
GetCategories()
```

and replaced it with the modern Taxonomy API:

```txt
/commerce/taxonomy/v1/category_tree/{category_tree_id}
```

This patch replaces the category download process with Taxonomy API calls while preserving WP-Lister's existing database structure and category handling.

---

## Issues Observed In Official Releases

### Original Category Fix Release

* No feedback in the "Updating site specific details from eBay..." task window.
* Categories load silently in the background.
* Category ordering is no longer alphabetical.
* Category loading relies on multiple API calls and task execution.
* Some users report incomplete category imports.

### Later Official Category Update

* Uses the Taxonomy API but performs multiple subtree requests.
* Depends on task processing completing successfully.
* More API requests are required to build the full category tree.
* Some users continue to report missing or incomplete category structures.

---

## Patched Version

This version:

* Uses the modern eBay Taxonomy API.
* Downloads the complete category tree in a single request.
* Caches the category tree locally during import.
* Preserves WP-Lister's original task/progress window behaviour.
* Restores alphabetical category ordering.
* Repopulates the existing `wp_ebay_categories` table without schema changes.
* Requires no changes to any other plugin files.
* Keeps all modifications isolated to:

```txt
/classes/model/EbayCategoriesModel.php
```

---

## Advantages Of This Approach

* Fewer API requests.
* Reduced dependency on task queue execution.
* Simpler implementation.
* Easier to maintain.
* Easier to merge with future plugin updates.
* Preserves existing WP-Lister category functionality.

---

## Compatibility

Developed against WP-Lister for eBay after the eBay Trading API category deprecation (April 2026).

This patch only modifies category synchronisation and does not alter:

* Listing creation
* Inventory synchronisation
* Order management
* Profile management
* Item specifics handling
* OAuth authentication

---

## Disclaimer

This is an unofficial community patch and is not affiliated with or endorsed by WP-Lister or eBay.

Use at your own risk and test thoroughly before deploying to a production environment.
