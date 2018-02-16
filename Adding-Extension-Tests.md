## ADDING EXTENSION TESTS

1. Open the following directory:
	`[PATH_TO_MAGENTO_CORE]/dev/tests/acceptance`
2. Open the `.env` file in the `acceptance` directory.
	* **IF** you only see `.env.dist` please run: `./vendor/bin/robo build:project`
3. Uncomment the `#CUSTOM_MODULE_PATH` attribute:
	`CUSTOMER_MODULE_PATHS=`
4. Set the **FULL PATH** to your Modules MFTF Test directory:
	`CUSTOM_MODULE_PATHS=[PATH_TO_MAGENTO_CORE]/app/code/Magento/[MODULE_NAME]/Test/Functional`
5. Save your work.
6. Run:
	`./vendor/bin/robo generate:tests`