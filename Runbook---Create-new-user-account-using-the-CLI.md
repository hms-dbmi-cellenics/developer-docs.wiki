The preferred way to create accounts is using the website. Using the website, the user will receive an email to confirm his account email. If you need to create it beforehand without the user's input you can either use the CLI or aws console. 

**Note** do not create accounts using aws console because there is no way to 1) add the user name during the account creation 2) modify the account once created to add the user name. **The platform will crash on login for accounts without username**.

# CLI

When using the CLI we will create a complete user account by setting the `email_verified` to `true` and setting up a permanent password. This will allow us to log in into the account and upload any data needed. Once the data is uploaded and just before sharing the account with the user, we will set the user state to `FORCE_CHANGE_PASSWORD` so that we 
Use the following bash code to create a new account:

1. Create the user account and set a permanent password.

```
EMAIL=ender@wiggin.com
USERNAME="Ender Wiggin"
PASSWORD=TMP_PASSWORD="Tmp_$(date '+%Y-%m-%d')_$(openssl rand -base64 6) # or set any temporary password you want, ideally something not static
COGNITO_PRODUCION_POOL_ID= ... # get this value in aws cognito console, it's called `Pool Id`

echo ${PASSWORD}

# create account
aws cognito-idp admin-create-user \
    --user-pool-id "${COGNITO_PRODUCTION_POOL_ID}"  \
    --username "${EMAIL}" \
    --message-action "SUPPRESS" \ # do not send an email to the user with the password
    --user-attributes "Name=email,Value=${EMAIL}" "Name=name,Value=${USERNAME}" "Name=email_verified,Value=true"

# set permanent password to allow us to log in without notifying user
aws cognito-idp admin-set-user-password \
    --user-pool-id $COGNITO_PRODUCTION_POOL  \
    --username "${USERNAME}" \
    --password "${PASSWORD}" --permanent
```
2. Update user data or whatever needed.
```
aws cognito-idp admin-set-user-password \
    --user-pool-id ${COGNITO_PRODUCTION_POOL}  \
    --username "${EMAIL}" \
    --password "${PASSWORD}"
```