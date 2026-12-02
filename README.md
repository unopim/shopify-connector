# UnoPim Shopify Connector

Effortlessly integrate your Shopify store with UnoPim for seamless product data management and synchronization. You can currently export catalogs, including categories and both simple and variant products, from UnoPim to Shopify.

> [!WARNING]
> **This repository is archived and no longer maintained.** This is the final open-source version. No further updates, bug fixes or support will be provided here, and issues and pull requests are closed.
>
> **Continue with [UnoPim Shopify Connector](https://unopim.com/extensions/unopim-shopify-connector/)**, the actively maintained edition. It includes everything in this package plus real-time product sync, scheduled exports, Shopify catalogs and catalog prices, advanced export filters, association mapping, external image and video URL mapping, money and measurement metafields, and ongoing compatibility with the latest UnoPim and Shopify API versions.
>
> Existing installs keep working with your current data: the maintained edition uses the same `Webkul\Shopify` namespace and database tables, so you can upgrade in place.

## Requiremenets:
* **Unopim**: v3.1.x
  
## ✨ Features

- **One-Click SaaS Install via UnoPIM-Shopify Connector App**  
  Install the UnoPIM connector app from Shopify, fill in your UnoPIM integration details, and click Connect — no manual credential creation in UnoPIM.

- **Bulk Export & Import**  
  Products can be exported and imported in bulk for faster syncing of large catalogs.

- **Sync Multiple Stores**  
  This feature exports products from UnoPim to Shopify and allows syncing multiple Shopify stores.

  ![Sync Multiple Stores Interface](https://raw.githubusercontent.com/unopim/temp-media/refs/heads/main/Shopify-Connector/Sync%20Multiple%20Stores.png)

- **Export Attribute Mapping**  
  With this module, you can map attributes to export the attribute from UnoPim to Shopify.

  ![Export Attribute Mapping Interface](https://raw.githubusercontent.com/unopim/temp-media/refs/heads/main/Shopify-Connector/Export%20Attribute%20Mapping.png)
 
- **Locale Mapping**  
  This feature allows you to map all UnoPim published locale to corresponding Shopify locale.

  ![Locale Mapping Interface](https://raw.githubusercontent.com/unopim/temp-media/refs/heads/main/Shopify-Connector/Locale%20Mapping.png)

- **Metafields Mapping**  
  You can map Meta fields like strings, integers, and JSON strings to easily export product details from UnoPim to Shopify.

  ![Metafields Mapping Interface](https://raw.githubusercontent.com/unopim/temp-media/refs/heads/main/Shopify-Connector/Metafields%20Mapping.png)

- **Metaobjects**  
  Create and manage Shopify metaobject definitions and entries from UnoPim, and link them to products through metaobject reference metafields.

- **Extended Metafield Types**  
  Map a wide range of metafield types — text, integer, JSON, file/image/video reference, email, link, ID, date & time, and product, variant, collection and metaobject references.

- **Tags, MetaFields, and Other Settings**  
  This module provides additional settings for exporting products data from UnoPim to Shopify.

  ![Tags, MetaFields, and Other Settings Interface](https://raw.githubusercontent.com/unopim/temp-media/refs/heads/main/Shopify-Connector/Tags%2C%20MetaFields%2C%20and%20Other%20Settings.png)

- **Filter Data From Export**  
  Channel, Currency, and Product (SKU) are among the data that may be filtered with this module.

  ![Filter Data From Export Interface](https://raw.githubusercontent.com/unopim/temp-media/refs/heads/main/Shopify-Connector/Filter%20Data%20From%20Export.png)

- **Export Product**  
  This module allows you to export products from UnoPim to Shopify along with associated data, such as an attribute, image, and all.

  ![Export Product Interface](https://raw.githubusercontent.com/unopim/temp-media/refs/heads/main/Shopify-Connector/Export%20Product.png)

- **Export Category**  
  This module allows you to export the category to Shopify from Unopim.

  ![Export Category Interface](https://raw.githubusercontent.com/unopim/temp-media/refs/heads/main/Shopify-Connector/Export%20Category.png)


## Installation with composer

- Run the following command
```
composer require unopim/shopify-connector
```

* Run the command to execute migrations and clear the cache.

```bash
php artisan shopify-package:install;
php artisan optimize:clear;
```

## **Enable Queue Operations**  
   - Start the queue to execute actions, such as job operations, by running the following command:
     ```bash
     php artisan queue:work
     ```
   - If the `queue:work` command is configured to run via a process manager like Supervisor, restart the Supervisor (or related) service after module installation to apply changes:
     ```bash
     sudo service supervisor restart
     ```

This ensures that the latest updates to the module are reflected in all background tasks.

## Running Test Cases with composer

1. **Register Test Directory**  
   In the `composer.json` file, register the test directory under the `autoload-dev` `psr-4` section:
   ```json
   "Webkul\\Shopify\\Tests\\": "vendor/unopim/shopify-connector/tests/"
   ```

2. **Configure TestCase**  
   Open the `tests/Pest.php` file and add this line:

   ```php
   uses(Webkul\Shopify\Tests\ShopifyTestCase::class)->in('../vendor/unopim/shopify-connector/tests');
   ```

3. **Dump Composer Autoload for Tests**  
   ```bash
   composer dump-autoload
   ```

4. **Run Tests**  
   To run tests for the Shopify package, use the following command:

   ```bash
   ./vendor/bin/pest ./vendor/unopim/shopify-connector/tests
   ```
## Installation without composer

Download and unzip the respective extension zip. Rename the folder to `Shopify` and move into the `packages/Webkul` directory of the project's root directory.

1. **Regsiter the package provider**
   Add the following to `bootstrap/providers.php` at the top, add the use statement

   ```php
      use Webkul\Shopify\Providers\ShopifyServiceProvider;
   ``` 

   In the return array, in the Webkul package service providers section, add:

   ```php
      ShopifyServiceProvider::class,
   ``` 
2. In the `composer.json` file register the test directory under the `autoload` `psr-4` section

   ```json
   "Webkul\\Shopify\\": "packages/Webkul/Shopify/src"
   ```
3. **Run below given commands**
   
   ```bash
   composer dump-autoload
   php artisan shopify-package:install
   php artisan optimize:clear
   ```
## Enable Queue Operations

After installing the Shopify Connector module, start the Laravel queue worker to process background jobs:

```bash
php artisan queue:work
```

If your queue workers are managed by **Supervisor** (or another process manager), restart the workers so they load the latest module changes.

Restart the Laravel queue workers:

```bash
php artisan queue:restart
```

Or, if you are using **Supervisor** to manage the queue workers, restart the Supervisor service (or restart the specific queue consumer):

```bash
sudo service supervisor restart
```

This ensures that all background jobs use the latest version of the Shopify Connector module and that queued operations are processed correctly.


## Running test cases
1. **Register Test Directory**
   Register test directory in `composer.json` under the `autoload-dev` `psr-4` section

   ```json
   "Webkul\\Shopify\\Tests\\": "packages/Webkul/Shopify/tests"
   ```
2. **Configure TestCase**
   * Configure the testcase in `tests/Pest.php`. Add the following line:

   ```php
   uses(Webkul\Shopify\Tests\ShopifyTestCase::class)->in('../packages/Webkul/Shopify/tests');
   ```
3. **Dump Composer Autoload for Tests**  
   * Dump composer autolaod for tests directory

   ```bash
   composer dump-autoload;
   ```
4. **Run Tests**
   * Run tests for only this package with the below command

   ```bash
   ./vendor/bin/pest ./packages/Webkul/Shopify/tests/Feature
   ```
---

## 🚀 Upgrade Guide

Follow the steps below to upgrade the Shopify module to the latest version:

### 1. Update Module Files
Replace the existing Shopify module with the latest version:

---

### 2. Run Database Migration
Execute the following command to update your database:

   ```bash
   php artisan migrate
   ```
> This step is mandatory to apply new database changes (e.g., added columns like `clientId`, `clientSecret`).

---

### 3. Clear Cache (Recommended)

   ```bash
   php artisan optimize:clear
   ```
---

### ⚠️ Important Notes

- Skipping migration may result in errors like:
  SQLSTATE[42S22]: Column not found: Unknown column 'clientId'
- Always take a database backup before upgrading.

--- 
