The preferred way to create accounts is using the website. Using the website, the user will receive an email to confirm his account email. If you need to create it beforehand without the user's input you will need to use the CLI. 

**Note** do not create accounts using aws console because there is no way to either 1) add the user name during the account creation 2) modify the account once created to add the user name. **The platform will crash on login for accounts without username**.

Use the following bash code to create a new account:


```
EMAIL=ender@wiggin.com
USERNAME="Ender Wiggin"
TMP_PASSWORD=TMP_PASSWORD="Tmp_$(date '+%Y-%m-%d')_$(openssl rand -base64 6) # or set any temporary password you want, ideally something not static
COGNITO_PRODUCION_POOL_ID= ... # get this value in aws cognito console, it's called `Pool Id`

echo ${TMP_PASSWORD}

aws cognito-idp admin-create-user \
    --user-pool-id "${COGNITO_PRODUCTION_POOL_ID}"  \
    --username "${EMAIL}" \
    --temporary-password "${TMP_PASSWORD}" \
    --user-attributes "Name=email,Value=${EMAIL}" "Name=name,Value=${USERNAME}" "Name=email_verified,Value=true"
```