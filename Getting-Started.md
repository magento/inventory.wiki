# GETTING STARTED

## DEV DOCS
* [Getting started with the Magento Functional Testing Framework | Magento 2 Developer Documentation](http://devdocs.magento.com/guides/v2.2/magento-functional-testing-framework/release-2/getting-started.html)

## BRIEF GETTING STARTED
1. Clone Magento Core: [magento/magento2](https://github.com/magento/magento2)
	* `git clone https://github.com/magento/magento2.git magento-core`
2. *CD* to your **magento-core**:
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