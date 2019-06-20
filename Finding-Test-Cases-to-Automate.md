1. Go to **HipTest**: [HipTest - MSI](https://app.hiptest.com/projects/69435/test-plan/folders/409056)
	* if you don't have access to MSI at HipTest, please request it in [#msi](https://magentocommeng.slack.com/messages/C5FU5E2HY) or [#msi-mftf-testing](https://magentocommeng.slack.com/messages/C99UU1NLE) slack channels.
2. It's better to choose a _High Severity_ scenario for automation.
	* High Severity: **severity:s0**, **severity:s1**
	* Lower Severity: **severity:s2**,  **severity:s3**, **severity:s4**
	* Unknown Severity: **severity:s?** (Some test cases were not triaged yet)
		![Automation Status](https://i.imgur.com/uSwRwtY.png)
3. Make sure that "**AutomationStatus**" tag to the scenario in HipTest is **None** or **Skipped**. This means that described flow is not automated at all or existing test needs maintenance.
		![ZenHub Automation Status](https://i.imgur.com/DUvgysn.png)
4. File ticket in [Magento Inventory issue tracker](https://github.com/magento/inventory/issues) describing the test automation flow and link to the HipTest.