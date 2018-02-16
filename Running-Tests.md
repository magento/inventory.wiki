1. *CD* to the **acceptance** test directory:
	* `cd [PATH_TO_MAGENTO_CORE]/dev/tests/acceptance`
2. Generate the Tests:
	* `./vendor/bin/robo generate:tests`
3. There are a few different ways you could run your Tests:
	1. Full Suite of Tests: `./vendor/bin/robo functional`
	2. Specific Group of Tests: `./vendor/bin/robo group [GROUP_NAME]`
	3. MSI Tests: `./vendor/bin/robo group msi`