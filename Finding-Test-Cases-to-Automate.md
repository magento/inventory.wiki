1. Go to **HipTest**: [HipTest - MSI](https://hiptest.net/app/projects/69435/test-plan/folders/409056)
	* if you don't have access to MSI at HipTest, please request it in [#msi](https://magentocommeng.slack.com/messages/C5FU5E2HY) or [#msi-mftf-testing](https://magentocommeng.slack.com/messages/C99UU1NLE) slack channels.
2. Choose a _High Severity_ scenario for automation.
	* High Severity: **severity:s0**, **severity:s1**
	* Lower Severity: **severity:s2**,  **severity:s3**, **severity:s4**
		![Automation Status](https://i.imgur.com/uSwRwtY.png)
3. Add the appropriate "**AutomationStatus:________**" tag to the scenario in HipTest (i.e. **AutomationStatus:InProgress**).
		![ZenHub Automation Status](https://i.imgur.com/DUvgysn.png)
	* **InProgress**
		* The Test is under development.
	* **PendingAutomation**
		* Waiting for MFTF enhancements.
	* **PR-To-Mainline-Pendin**
		* The Test is part of an Open PR.
	* **Automated**
		* The Test has been merged to Mainline.
	* **Manual**
		* The Test is too complex to Automate.
4. Go to **ZenHub**: [ZenHub - magento-engcom/MSI](https://app.zenhub.com/workspace/o/magento-engcom/msi/boards?repos=91593797)
5. Create a **ZenHub** issue under the Epic: [_MFTF Test Coverage_](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/450)
	1. ZenHub Title format: **[Feature-Story] Test Title**
		* i.e.  **[Configuration-DeleteSources] Source deleted from Manage Sources grid by Delete mass action by Admin user.**
	2. Add the following information to the ZenHub issue:
		* **HipTest**: https://hiptest.net/app/projects/XXXXX/test-plan/folders/XXXXXX/scenarios/XXXXXXX
	3. Add ZenHub link to HipTest Description:
		* **ZenHub Ticket**: https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/XXXX
5. Once the Test Case is part of an Open PR replace the ZenHub label with “**PR-To-Mainline-Pending**”.
	* i.e. **AutomationStatus:PR-To-Mainline-Pending**
6. Once the Test Case is merged to Mainline MSI replace the ZenHub label with “**Automated**”.
	* i.e. **AutomationStatus:Automated**