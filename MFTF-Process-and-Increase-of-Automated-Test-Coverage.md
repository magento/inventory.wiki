1. HipTest is a source of truth for automated test coverage as well as regression testing.
2. HipTest scenarios should be extended and components/business cases which are not covered at the moment (this is the most challenging part).
3. All test cases in HipTest must be triaged by Product Owner and the corresponding label which describes priority should be assigned to them S0/S1/S2/S3
4. All the test cases which have S0/S1 label assigned is a matter of automation with MFTF.
5. For all the S0/S1 scenarios a corresponding GitHub issue should be created. All these issues should have ["MFTF (Functional Test Coverage)"](https://github.com/magento-engcom/msi/labels/MFTF%20%28Functional%20Test%20Coverage%29) label assigned on GitHub.
6. Both HipTest scenario and a GitHub issue are interlinked so that HipTest scenario has a reference to GitHub issue and vice versa.
7. One GitHub issue corresponds to *the only* HipTest scenario, so the relationship between HipTest and GitHub issues is **1-to-1**.

It should look like:

## GitHub issue
GitHub issue has a reference to HipTest scenario and the name of the issue on GitHub is **identical to the use-case on HipTest**.
![Github](https://i.imgur.com/PrvFXS6.png)

## HipTest Scenario
The Scenario on HipTest has linkage to GitHub as well
![HipTest](https://i.imgur.com/Xqjx2kM.png)

8. When a Pull Request created in a scope of GitHub issue, and then the PR is merged we should add label "Automated" to the correesponding HipTest scenario.

6. соответственно когда ставится ПР в рамках GitHub issue, и этот ПР мерджится, нужно закрвая тикет отметить сценарий в HipTest как "Automated"
Это весь процесс и он достатончо успешно работал (у нас не было потерянных тестов), когда у нас работали 4 инженера, которые писали MFTF тесты.
Поэтому я не вижу поводов для проблем, в ситуации когда инженер всего 1
теперь отвечаю на твои вопросы:
> сейчас мы не можем ни установить 1-1 соответствие между тестом и тест кейсом из данных,
почему не можем? если тест кейс и тест взаимно пролинкованы.
> и если мы хотим посмотреть в каком компоненте качество mftf тестов ниже всего,
для этого нам вообще достатоно оценить количество тест кейсов, которые имеют лейбу "Automated" в каком-то HipTest компоненте.
можно делать статистику по в процентах по каждому компоненту.
Например, в поимке 10 P0/P1 тест кейсов всего и 4 отмечены лейбами "Automated" , это значит , что покрытие автоматизированными тестами - 40%

>вариант - устанавливать соответствие по имени теста и имени сценария.
у нас это уже работает в дополнении к взаимным ссылкам
Из небольших проблем:

У нас сейчас почему-то изменилсись ID папок для тесткейсов
и например есть задача https://github.com/magento-engcom/msi/issues/1360
которая ссылается на тикет в HipTest - https://app.hiptest.com/projects/69435/test-plan/folders/432042/scenarios/1446632
которая возвращает 404 ошибку , из-за того что folder ID - *432042* поменялся

но сам такой тикет легко ищется в ХипТесте по имени "Order with Virtual product on Single stock mode canceled from Admin "
Screen Shot 2018-12-07 at 9.37.53 AM.png 

и вот эта задача в ХипТест - https://app.hiptest.com/projects/69435/test-plan/folders/735224/scenarios/1446632
app.hiptest.com
Hiptest - Agile test management tool
Create maintainable acceptance tests in plain text, with unique refactoring capabilities, for your agile projects.
Поэтому я с одной стороны не вижу проблем которые ты описал, а с другой не вижу поводов вводить какую-то дополнительную автоматизацию в процессе где задействован 1 человек и в процессе там где она не была нужна когда работало 4 челвоека