# Libraries cheatsheet
### Useful
$libraries.useful
* ehgs: 
  * quickRender(page, injectData)
  * plug(data)
* pehgs: 
  * parseJson(array)
  * quickRedirect(path)
  * setHeader(header)
  * ternary(conditional, ehgIfTrue, ehgIfFalse)
  * upload()

### Access
$libraries.access
* pehgs: 
  * restrictTo(level, failRedirect)
  * logout() 
  * login()
* ehgs: 
  * me()
* isAuth(request)

### Users
* fcs: 
  * create(leanInstance)
  * byId(id) -> 
    * get()
    * delete()
    * update(leanInstance)
  * byUsername(username) -> 
    * get()
    * delete()
    * update(leanInstance)
  * byRights(username) -> 
    * get()
    * delete()
    * update(leanInstance)
    * count()
  * get(page, length)
* ehgs:
  * create(leanInstance)
  * byId(id) -> 
    * get()
    * delete()
    * update(leanInstance)
  * byUsername(username) -> 
    * get()
    * delete()
    * update(leanInstance)
  * byRights(username) -> 
    * get()
    * delete()
    * update(leanInstance)
    * count()
  * get(page, length)
* pehgs:
  * create(leanInstance)
  * byId(id) -> 
    * get()
    * delete()
    * update(leanInstance)
  * byUsername(username) -> 
    * get()
    * delete()
    * update(leanInstance)
  * byRights(username) -> 
    * get()
    * delete()
    * update(leanInstance)
    * count()
  * get(page, length)
### Mailer
* sendMails(mails)
* pehgs: 
  * sendMail(fromArg, toArg, mailArg)
```
{
  from: from,
  to: to,
  subject: mail.subject,
  html: mail.html,
  text: mail.text
}
```