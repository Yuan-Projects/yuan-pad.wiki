## Comments 
* **Get comments by page id.**

    This API returns all comments if the pagination is turned off, the page number specified in the GET parameter will be ignored.

    URL: `index.php?controller=post&action=list`

    Method: GET

    Params: page Number Optional

    ```
{
  "statusCode": 200,
  "statusText": "OK",
  "response": {
    "comments": [{
      "id": "54",
      "ip": "127.0.0.1",
      "uid": null,
      "uname": "anonymous",
      "post_content": "hhhhhhhh",
      "time": "566666",
      "reply_content": null,
      "reply_time": null,
      "b_username": null
    }],
    "total": 1
  }
}
    ```
or

    ```
{
  "statusCode": 404,
  "statusText": "Not Found",
  "response": {
    "comments": [],
    "total": 0
  }
}
    ```

* **Create a comment.**

    URL: `index.php?controller=post&action=create`

    Method: POST

    Parameters: user, content

    Response:

    ```
{
    "statusCode": 200,
    "statusText": "OK",
    "response": {
        "insert_id": 5
    }
}
    ```

* **Update a comment.**

    Update a comment, the root user only.

    URL: `index.php?controller=post&action=update`

    Parameters: mid, update_content

* **Show detailed information of a comment.**

    URL: `index.php?controller=post&acton=show`
    
    Method: GET

    Parameters: mid

* **Delete a comment. Root user only.**

    URL: `index.php?controller=post&action=delete`

    Method: POST

    Parameters: mid

* **Delete multiple comments. Root user only.**

    URL: `index.php?controller=post&action=delete_multi_messages`

    Method: POST

    Parameters: select_mid

* **Delete all comments. Root user only.**

    URL: `index.php?controller=post&action=deleteAll`
 
    Method: POST

    Parameters: N/A

## Replies

* **Create a reply.** Root User Only

    URL: `index.php?controller=reply&action=create`

    Method: POST

    Parameters: mid, content

* **Show the detailed information of a reply** Root user only.
   
    URL: `index.php?controller=reply&action=show`

    Method: GET

    Parameters: mid

* **Delete a reply** Root user only.

    URL: `index.php?controller=reply&action=delete`

    Method: POST

    Parameter: mid

* **Delete all replies** Root user only.
  
    URL: `index.php?controller=reply&action=deleteAll`

    Method: POST

    Parameters: N/A


## IP Filter

* Add an IP to the black list. Note only the root user is allowed to call this API.

  URL: index.php?controller=badip&action=create

  Method: POST

  Parameter: ip Required.


  ```
{
    "statusCode": 200,
    "statusText": "OK",
    "response": []
}
  ```

* Remove one or more IP from the black list. Note only the root user is allowed to call this API.

  URL: index.php?controller=badip&action=update

  Method: POST

  Parameter: select_ip Required.


  ```
{
    "statusCode": 200,
    "statusText": "OK",
    "response": []
}
  ```

## Site Configurations
* Update Site Configurations. Note only the root user is allowed to call this API.
  
  URL: `index.php?controller=config&action=update`

  Method: `POST`

  Parameters: board_name, site_close, close_reason, admin_email, copyright_info, filter_words, valid_code_open, page_on, num_perpage, theme, timezone, lang, password, filter_type, allowed_tags

  ```
{
    "statusCode": 200,
    "statusText": "OK",
    "response": []
}
  ```

* **Returns all site configuration except admin password and filter words.**

    URL: `index.php?controller=config&action=show`

    Method: GET

    Parameters: N/A

* **Returns all site configuration except admin password.**

    URL: `index.php?controller=config&action=showAll`

    Method: GET

    Parameters: N/A

* **Returns translations according to the site language set.**

    URL: `index.php?controller=config&action=getTranslations`

    Method: GET

    Parameters: N/A


## Users

* **Get all users.** Root User Only.

    URL: `index.php?controller=user&action=list`

    Method: GET
 
    Parameters: N/A

    ```
{
    "statusCode": 200,
    "statusText": "OK",
    "response": [{
        "uid": "52",
        "username": "test",
        "password": "test",
        "email": "test@ss.com",
        "reg_time": "4444"
    }]
}
    ```

* **Get a specified user information by uid**

    URL: `index.php?controller=user&action=show`

    Method: GET

    Parameters: uid


    ```
{
    "statusCode": 200,
    "statusText": "OK",
    "response": {
        "uid": "52",
        "username": "test",
        "password": "test",
        "email": "test@ss.com",
        "reg_time": "4444"
    }
}
    ```

    or 

    ```
{
    "statusCode": 404,
    "statusText": "Not Found",
    "response": "\u7528\u6237\u4e0d\u5b58\u5728."
}
    ```

* **Sign Up**

    URL: `index.php?controller=user&action=create`

    Method: POST

    Parameters: user, pwd, email

  ```
  {
    "user": "myusername",
    "uid": 18
  }
  ```
* **User Update**

    URL: `index.php?controller=user&action=update`

    Method: POST

    Parameters: mid, user, pwd, email

  ```
  {
    "status": "OK"
  }
  ``` 
* **Sign In**
  

    URL: `index.php?controller=user&action=login`

    Method: POST

    Params: user, password

    URL: 

  ```
  {
    "admin": "adminusername",
    "session_name": "xxx",
    "session_value": "xxx"
  }
  ```

  ```
  {
    "user": "myusername",
    "uid": 11,
    "session_name": "xxx",
    "session_value": "xxx"
  }
  ```

* **Delete a user** Root User Only.

    URL: `index.php?controller=user&action=delete`

    Method: POST

    Parameters: uid



* **Remove all users** Root User Only.

    URL: `index.php?controller=user&action=deleteAll`

    Method: POST

    Parameters: N/A


* **Remove multiple users** Root User Only.

    URL: `index.php?controller=user&action=delete_multi`

    Method: POST

    Parameters: select_uid

* **Sign Out**

    URL: `index.php?controller=user&action=logout`   

    Method: POST

    Parameters: N/A

* **Get current user identity**

    URL: `index.php?controller=user&action=getUserInfo`   

    Method: GET

    Parameters: N/A

## Search

URL: `index.php?controller=search`

Method: POST or GET

Parameter: s 

```
{
    "statusCode": 200,
    "statusText": "OK",
    "response": [{
        "id": "54",
        "ip": "127.0.0.1",
        "uid": null,
        "uname": "anonymous",
        "post_content": "hhhhhhhh",
        "time": "566666",
        "reply_content": null,
        "reply_time": null,
        "b_username": null
    }]
}
```

or 

```
{
    "statusCode": 404,
    "statusText": "Not Found",
    "response": []
}
```

## RSS output

URL: `index.php?action=rss`

Method: GET

Parameters: N/A

## Administration Control Panel

* **Site Overview Information** Root user only.

    URL: `index.php?controller=site&action=getOverviewInfo`

    Method: GET

    Parameters: N/A

    ```
{
  "statusCode": 200,
  "statusText": "OK",
  "response": {
    "commentsTotal": 1,
    "repliesTotal": 0,
    "appVersion": "1.2",
    "phpVersion": "5.5.15",
    "gdVersion": "2.0.35",
    "registerGlobals": "Off",
    "magicQuotesGPC": "Off",
    "zipSupport": "On"
  }
}
    ```
## MISC 

* Show the CAPTCHA image.

    URL: `index.php?action=captcha`

    Method: GET

    Parameters: N/A