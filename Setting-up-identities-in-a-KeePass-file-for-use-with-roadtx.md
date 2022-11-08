Several roadtx commands accept identities loaded from a KeePass file. To support MFA, the accounts need to be set up in a specific way. This page describes the process.

First, create the account in Azure AD if it does not yet exist.

Then, sign in with the account. In this example, I'm using the account `mfaenroll@iminyour.cloud`.

![image](https://user-images.githubusercontent.com/1773762/200653341-5e1d7d1f-3b30-4363-ba51-70444d742de1.png)

The first sign-in will prompt you to change the password. Make sure to add a KeePass entry for this identity with the correct password.

![image](https://user-images.githubusercontent.com/1773762/200653538-5feca0d4-b80c-47c6-bbd1-4d0b3be3555c.png)

Now set up MFA for the account by heading to <https://aka.ms/mfasetup>.

You may need to set up a different method first, but ultimately we want to setup an authenticator app. Configure whatever is required and then go to the authentication methods page:

![image](https://user-images.githubusercontent.com/1773762/200654383-ad41cfba-cf55-42c9-a904-a04689e53fdb.png)

When adding an authenticator app, select "I want to use a different authenticator app"

![image](https://user-images.githubusercontent.com/1773762/200654456-6215d7e3-c52c-4448-bd24-6ba3af56bfa9.png)

In the next step, select "can't scan image" to obtain the TOTP secret.

![image](https://user-images.githubusercontent.com/1773762/200654562-047214bd-b509-461b-9711-7421de5818b2.png)

The secret should be added as an extra property in KeePass called `otp`:
![image](https://user-images.githubusercontent.com/1773762/200654700-54f4306c-90ca-4816-83b9-7204721edf65.png)

You can now click next. To test the secret, use the `roadtx getotp` command with your secret:

```
roadtx getotp -s secret
```

You can fill in this code in the confirmation tab.

For the best result, make sure to set the Authentication app as primary method in your account (preferably the only method!).

![image](https://user-images.githubusercontent.com/1773762/200655288-9071d0c8-f8cb-4cd3-b91e-96e601cd388c.png)

You should now be able to use the roadtx commands with the keepass database and automatic MFA.