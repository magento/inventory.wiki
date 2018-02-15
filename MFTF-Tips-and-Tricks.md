## TIPS AND TRICKS

1. PHPStorm 2017.1+ Codeception Support
	* [Codeception Support Comes to PhpStorm 2017.1 | PhpStorm Blog](https://blog.jetbrains.com/phpstorm/2017/03/codeception-support-comes-to-phpstorm-2017-1/)
		[[MST/mftf/phpstorm-codeception-setup.png]]

2. ~Meta Data~
	1. If you are automating a feature of the Admin that is used quite often, i.e. Adding a Product, you should look into creating the Metadata for the object you are trying to create via the UI. This will allow you to quickly setup the same entity in the future without "driving" the UI saving you LOTS of time in your test.
	2. *~TOOL~*
		* Charles Proxy - Capture Network Traffic: https://www.charlesproxy.com/download/
		1. Start Charles Proxy and begin **recording**.
		    [[MSI/mftf/charles-proxy-recording.png]]
		2. Create the entity you need using the Admin UI.
		    [[MSI/mftf/save-via-admin.png]]
		3. Locate the **POST** request for your Store.
		    [[MSI/mftf/charles-proxy-post-request.png]]
		4. The **POST** request will have most of the details that you will need for your **MetaData**.
		    [[MSI/mftf/post-meta-data.png]]

3. ~Action Groups~
	1. Available Action Groups worth noting:
		1. **LoginAsAdmin**
		2. **LogoutOfAdmin**
		3. **AdminSaveAndClose**
		4. **AdminGridSearchByKeyword(VALUE)**
		5. **AdminGridFilterSearchResultsByInput(SELECTOR, VALUE)**
		6. **AdminClearGridFiltersIfPresent**

4. ~List Existing Files~
	1. Locate a list of **Action Groups**, **Pages**, **Sections**, **Data** and **Meta Data** using the following Terminal commands:
		* `ls -lG tests/functional/Magento/FunctionalTest/*/ActionGroup`
		* `ls -lG tests/functional/Magento/FunctionalTest/*/Data`
		* `ls -lG tests/functional/Magento/FunctionalTest/*/Metadata`
		* `ls -lG tests/functional/Magento/FunctionalTest/*/Page`
		* `ls -lG tests/functional/Magento/FunctionalTest/*/Section`