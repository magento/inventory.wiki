### OFFICIAL MFTF DEV DOCS
* [Getting started with the Magento Functional Testing Framework | Magento 2 Developer Documentation](http://devdocs.magento.com/guides/v2.2/magento-functional-testing-framework/release-2/getting-started.html)

***

Below is a rough overview of the key steps outlined in the Official MFTF Dev Docs tailored to Extension Developers and the MSI project.

1. Clone MSI Repo
`git clone https://github.com/magento-engcom/ms.git msi`
2. *CD* to the **acceptance** test directory of **msi**:
	* `cd msi/dev/tests/acceptance`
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