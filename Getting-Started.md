## DEV DOCS
* [Getting started with the Magento Functional Testing Framework | Magento 2 Developer Documentation](http://devdocs.magento.com/guides/v2.2/magento-functional-testing-framework/release-2/getting-started.html)

***

## GETTING STARTED

Below is a brief overview of the key sections in the MFTF Dev Docs tailored to Extension Developers and the MSI project.

1. Clone Magento Core: [magento/magento2](https://github.com/magento/magento2)
	* `git clone https://github.com/magento/magento2.git magento-core`
		* **MSI - PLEASE NOTE**: The MSI Magento2 repo is NOT in sync with the changes that we have made to the XML Test Schema in the `magento2ce` Test repo. You will need to do all of the following edits in `magento-core`. You can place the Tests in the MSI repo though and reference them in `magento-core`.
2. *CD* to **magento-core**:
	* `cd [PATH_TO_MAGENTO_CORE]`
3. *CD* to the **acceptance** test directory:
	* `cd dev/tests/acceptance`
4. Install all of the dependencies:
	* `composer install`
5. Build the project:
	* `./vendor/bin/robo build:project`
6. Locate and Open the **.env** file.
7. Fill in the necessary details:
	* `MAGENTO_BASE_URL=`
	* `MAGENTO_BACKEND_NAME=`
	* `MAGENTO_ADMIN_USERNAME=`
	* `MAGENTO_ADMIN_PASSWORD=`