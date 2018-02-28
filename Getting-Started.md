### OFFICIAL MFTF DEV DOCS
* [Getting started with the Magento Functional Testing Framework | Magento 2 Developer Documentation](http://devdocs.magento.com/guides/v2.2/magento-functional-testing-framework/release-2/getting-started.html)

***

Below is a rough overview of the key steps outlined in the Official MFTF Dev Docs tailored to Extension Developers and the MSI project.

1. Clone the Magento2 Core repo: [magento/magento2](https://github.com/magento/magento2)
	* `git clone https://github.com/magento/magento2.git magento-core`
		* **MSI - PLEASE NOTE**: The [MSI Magento2 repo](https://github.com/magento-engcom/msi/) is NOT in sync with the changes that were committed to the XML Test Schema in the private `magento2ce` Test repo. You will need to do the following edits in `magento-core` so you can point MFTF to your MSI Tests.
			* MSI MFTF Test Location: https://github.com/magento-engcom/msi/tree/develop/dev/tests/acceptance
			* Magento Core MFTF Test Location: https://github.com/magento/magento2/tree/2.2-develop/dev/tests/acceptance
2. *CD* to **magento-core**:
	* `cd [PATH_TO_MAGENTO_CORE]`
3. *CD* to the **acceptance** test directory:
	* `cd dev/tests/acceptance`
4. Install the dependencies:
	* `composer install`
5. Build the project:
	* `./vendor/bin/robo build:project`
6. Locate and Open the **.env** file.
7. Fill in the minimal necessary details:
	* `MAGENTO_BASE_URL=`
	* `MAGENTO_BACKEND_NAME=`
	* `MAGENTO_ADMIN_USERNAME=`
	* `MAGENTO_ADMIN_PASSWORD=`