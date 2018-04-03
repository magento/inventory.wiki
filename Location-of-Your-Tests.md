1. In your GitHub branch you can store your MFTF Tests under the following directory:
	* `[PATH_TO_MAGENTO_MSI]/app/code/Magento/[MODULE_NAME]/Test/Acceptance`
	* Under `Acceptance` you need to follow the folder structure of other MFTF Test Modules:
		* `ActionGroup`
		* `Data`
		* `Metadata`
		* `Page`
		* `Section`
		* `Test`
2. You can locate Sample Template files for each of the above directories in the following directory:
	* `[PATH_TO_MAGENTO_CORE]/dev/tests/acceptance/tests/functional/Magento/FunctionalTest/SampleTemplates`

***

* In my [MSI branch](https://github.com/magento-pangolin/magento2ce/tree/MQE-727-MSI-Test-Cases) I stored my tests and data in the following directories:
	* `[PATH_TO_MAGENTO_MSI]/app/code/Magento/Inventory/Test/Acceptance`
	* `[PATH_TO_MAGENTO_MSI]/app/code/Magento/InventoryApi/Test/Acceptance`