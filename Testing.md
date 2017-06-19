<b> User Configurations </b> <br/>
admin/admin	- user with admin role <br/>
alice/alice	- user with household role <br/>
bob/bob	        - user with family member role <br/>
dsp/dsp         - user with family member role <br/>
Note: alice, bob & dsp are members of same family. <br/><br/>

<h1> Test Cases </h1>
<ul>

<li>
<b>A user related to another user - List Users of one family with House hold & view other user's profile.</b><br/>
- Login with alice, bob or dsp.<br/>
- Click on Family Members link.<br/>
- You will be redirected to the User List page, Users listed are of one family along with their house hold.<br/>
- On clicking on any user, you can see that user's public profile. <br/><br/>
</li>

<li>
<b>A user related to another user - House Hold adds new family member user.</b><br/>
- Login with alice.<br/>
- Click on Family Members link.<br/>
- Alice has a household role so he can see Add User fields in the page.<br/>
- Add new family member in alice's family by entering user details there.<br/><br/>
</li>

<li>
<b>House hold user lists all financial accounts of the family.</b><br/>
- login with alice.<br/>
- Alice has a household role so he can see Financial Accounts link, click on that link.<br/>
- You can see the list of financial accounts registered for the entire family. <br/><br/>
</li>

<li>
<b>House hold user adds new financial accounts for the family.</b><br/>
- login with alice.<br/>
- Alice has a household role so he can see Financial Accounts link, click on that link.<br/>
- You can see the list of financial accounts registered for the entire family. <br/>
- Click on the plus sign on the top right corner to add new financial account.<br/>
- Enter financial account detail.<br/>
- Click on add button to add the new financial account.<br/>
- New Financial account will be listed with other accounts.<br/><br/>
</li>

<li>
<b>House hold user updates/deletes existing financial accounts of the family.</b><br/>
- Login with alice.<br/>
- Alice has a household role so he can see Financial Accounts link, click on that link.<br/>
- You can see the list of financial accounts registered for the entire family. <br/>
- Click on the cog sign next to the financial account you want update.<br/>
- It will redirect to the edit page, modify the financial account details and click on update button or click on delete button to delete the financial account.<br/>
- On successful update/delete, you will be redirected to financial account list page.<br/><br/>
</li>

<li>
<b>House hold user or family member views the ledger with current net financial balance.</b><br/>
- login with alice, bob or dsp as all the users have right to see this page.<br/>
- Click on view ledger link.<br/>
- You can see the list of credit/debit entries on the right side of the page and net financial balance in right side of the page. <br/><br/>
</li>

<li>
<b>House hold user or family member adds new expense or credit entry in their account.</b><br/>
- login with alice, bob or dsp as all the users have right to see this page.<br/>
- Click on view ledger link.<br/>
- Click on the plus sign on the top right corner to add new credit/debit entry.<br/>
- Enter credit or debit transaction details.<br/>
- Click on add button to add the new entry.<br/>
- New credit/debit entry will be listed with other entries.<br/><br/>
</li>

<li>
<b>House hold user or family member updates/deletes existing expense or credit entry in their account.</b><br/>
- login with alice, bob or dsp as all the users have right to see this page.<br/>
- Click on view ledger link.<br/>
- Click on the cog sign next to the credit/debit entry, you want update.<br/>
- It will redirect to the edit page, modify the transaction details and click on update button or click on delete button to delete the transaction entry.<br/>
- On successful update/delete, you will be redirected to ledger page.<br/><br/>
</li>

<li>
<b>An admin creates a user.</b><br/>
- Login with admin user (admin/admin).<br/>
- Go to User List page.<br/>
- Enter new user details in top edit section.<br/>
- click on Add user button (+).<br/>
- User will be created and will be listed in the User List.<br/><br/>
</li>

<li>
<b>An admin lists all users.</b><br/>
- Login with admin user (admin/admin).<br/>
- Go to User List page.<br/>
- You can see all the users listed in this page.<br/><br/>
</li>

<li>
<b>An admin edits/updates a particular user.</b><br/>
- Login with admin user (admin/admin).<br/>
- Go to User List page.<br/>
- Click on cog icon next to the user you want to update, the user details will be populated in top edit section of the page.<br/>
- Modify the user details.<br/>
- click on update user button.<br/>
- User will be updated and will be listed in the User List.<br/><br/>
</li>

<li>
<b>An admin removes a user.</b><br/>
- Login with admin user (admin/admin).<br/>
- Go to User List page.<br/>
- Click on delete icon next to the user you want to delete.<br/>
- User will be deleted and user list will be rendered without that user.<br/><br/>
</li>

</ul>
