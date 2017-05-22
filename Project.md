<h2>Project Description (Online Finance Management)</h2>

<b>Problem statement</b><br/>
It is very hard to manage the personal finance of a family nowadays due to various sources of incomes and various kind of expenses. For example, for a family, the income sources might be salary, business, rents, etc. and the expenses can be any shopping, bill payment (gas, electricity, internet, phone), mortgage etc. So the complexity is very high and it becomes very tough to calculate the net amount you have at any particular moment. If we have the idea about the amount we have then we can plan the future and budget accordingly. 

<b>Proposed solution</b><br/>
Online Finance Management (OFM) is a website which would manage the financial activities of an individual or a household. Instead of maintaining these expenses in form of a notebook, I am trying to digitalize the process. This would 
mean that the user would just need to enter their daily expenses or link up the bank/credit accounts, and the rest of the tracking would be done by the website. This would save a lot of hassle on the side of the user. OFM will use the APIs provided by the various banks and credit card organizations and will automatically update and categorize the information. Overall OFM is one simple and organized place for the bills. User can pay bills on the go, and keep track of both online and offline bills—from credit cards to utilities, rent to the babysitter. It’s all in one place and easy to manage.


Potential domain objects (at least 3)<br/>
1 Bills (Phone Bill, Electricity Bill, Gas Bill, etc.)<br/>
2 Bank Accounts <br/>
3 Credit Cards <br/>
4 Income (Salary, Rent, Cash backs, etc.)<br/>
5 Other Expenses (Shopping, Grocery, etc.)
6 Mortgage (House, Car, etc.) <br/>
7 Insurance (Health, Car, House, etc.) <br/><br/>

Potential human users (at least 3)<br/>
1 Admin<br/>
2 Household (Role 1): the main owner of the family account.<br/>
3 Family Members (Role 2): member of the family whose finance is managed by household and have some rights to assist the household.<br/><br/>

Goals the user could accomplish using your Website (at least 3)<br/>
1 User will be able to add the details of their bank accounts, credit cards, etc.<br/>
2 They will be able to add their monthly expenses that will help them keep track of the finances during the entire month.<br/>
3 Their monthly expenses can include their various connections like Gas, Internet Electricity  and  Phone  connections,  and  their  rest  of  miscellaneous  expenses would be under the category of other expenses which would include grocery, personal shopping, travelling etc. <br/>
4 When the user pays the bills or records any expenses, those changes and the source of the payment will be reflected in the bank account details.<br/>
5 The user can view their account details anytime they wish to, along with viewing which bills are still to be paid and which ones are already paid.<br/>
6 The users can retrieve the detailed information about their monthly expenses, which includes where  they spent money and  the source by which  they paid. This information can be retrieved any time. This also helps the user to manage their budget accordingly.<br/><br/>

Human User to Human User relations (at least 2)<br/>
1 Admin adds various kinds of Banks for other users.<br/>
2 Admin adds various kinds of Credit Cards for other users.<br/>
3 Household adds family member in his account.<br/>
4 Household allows the family member to view the account status and other reports.<br/>
5 Family member helps the household in entering expenses.<br/>
6 Family member helps the household in adding bank/credit card details.<br/><br/>

Human User to Domain object relations (at least 2)<br/>
1 Household/family member(if allowed) adds bank accounts.<br/>
2 Household/family member(if allowed) adds credit card accounts.<br/>
3 Household/family member(if allowed) adds bills. <br/>
4 Household/family member(if allowed) adds Income details.<br/>
5 Household/family member(if allowed) adds Mortgage details.<br/>
6 Household/family member(if allowed) adds Insurance Details.<br/>
7 Household/family member(if allowed) retrieves all the added details (view the ledger).<br/>
8 Household/family member(if allowed) updates any added details<br/>


Domain object to Domain object relations (at least 2)<br/>
1 Bill debits the bank account.<br/>
2 Bill debits the credit card account.<br/>
3 Credit card generates a bill.<br/>
4 Mortgage generates a bill.<br/>
5 Insurance generates a bill.<br/>
6 Income credits the bank accounts.<br/>
7 Other expenses debits the bank account. <br/>
8 Other expenses debits the credit card account.