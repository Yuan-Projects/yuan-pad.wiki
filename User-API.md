## What can you do with User?

The API lets you do the following with the User resource. 

*   GET `index.php?controller=user&action=list`

    Receive a list of all users. (Root user only).

*   GET `index.php?controller=user&action=show&uid={userId}`

    Receive a single user.

*   POST `index.php?controller=user&action=create`
    
    Create a new user.

*   POST `index.php?controller=user&action=update`

    Update a user.

*   POST `index.php?controller=user&action=login`

    Login a user. 

*   POST `index.php?controller=user&action=delete`

    Remove a user permanently.

*   POST `index.php?controller=user&action=deleteAll`

    Remove all users permanently.

*   POST `index.php?controller=user&action=delete_multi`

    Remove multiple users permanently.

*   POST `index.php?controller=user&action=logout`

    Logout a user.

*   GET `index.php?controller=user&action=getUserInfo`

    Get current user's identity.

## User Properties
<table>
<thead>
  <tr><th>Property</th><th>Type</th><th>Description</th></tr>
</thead>
<tbody>
  <tr>
    <td>uid</td>
    <td>integer</td>
    <td><p><code>{ "uid": 5 }</code></p><p>The account id, note that the root user and anonymous users have the value of <code>-1</code>.</p></td>
  </tr>
  <tr>
    <td>user_type</td>
    <td>string</td>
    <td>
<p><code>{ "user_type": "regular"}</code></p>
<p>The type of the account is:  </p>
<ul>
<li>admin - The root user.
<li>regular - A regular account.
<li>guest - An anonymous account.
</ul>
</td>
  </tr>
  <tr>
    <td>username</td>
    <td>string</td>
<td><p><code>{ "username": "rainyjune" }</code></p><p>The user name of this account</p></td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td>
<td><p><code>{ "email": "email@example.com" }</code></p><p>Email address associated with this account</p></td>
  </tr>
</tbody>
</table>

## Endpoints

*   GET `index.php?controller=user&action=list`

    Get all users. (Root user only).

    Request:

    <table>
    <thead>
    <tr>
      <th>Request Header</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>RequestVerificationToken</td>
      <td>Required. Request without this request header will get an error something likes <p><code>{"statusCode":400,"statusText":"Bad Request","response":[]}</code><p></td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": [{
            "uid": 11,
            "username": "jobs",
            "email": "jobs@example.com",
            "user_type": "regular"
        }, {
            "uid": 10,
            "username": "steve",
            "email": "steve@example.com",
            "user_type": "regular"
        }]
    }
    ```

* GET `index.php?controller=user&action=show`

    Get a user by a specified user id. (Root user only or by the user himself)

    Request:

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>uid</td>
      <td>integer</td>
      <td>Required. <p>Request without this parameter will get an error something likes:</p> <p><code>{"statusCode":400,"statusText":"Bad Request","response":[]}</code><p>
<p>If you are an anonymous user and visit this API:</p>
<p><code>{"statusCode":401,"statusText":"Not Authorized","response":"Login required"}</code></p> 
<p>If you don't have permission to access this API, the following response returned:<p>
<p><code>{"statusCode":403,"statusText":"Forbidden","response":[]}</code></p>
      </td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "uid": 11,
            "username": "jobs",
            "email": "jobs@example.com"
        }
    }
    ```

* POST `index.php?controller=user&action=create`

    Create a new user.

    Request:

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>user</td>
      <td>string</td>
      <td>The user name</td>
    </tr>
    <tr>
      <td>pwd</td>
      <td>string</td>
      <td>The user password</td>
    </tr>
    <tr>
      <td>email</td>
      <td>string</td>
      <td>Email address associated with this account</td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "uid": 14,
            "username": "newuser",
            "email": "testuser@example.com",
            "user_type": "regular"
        }
    }
    ```

* POST `index.php?controller=user&action=update`

    Update a user. (A specific user is only allowed to update by himself or the root user)

    Request:

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>uid</td>
      <td>integer</td>
      <td>The account id</td>
    </tr>
    <tr>
      <td>user</td>
      <td>string</td>
      <td>The user name</td>
    </tr>
    <tr>
      <td>pwd</td>
      <td>string</td>
      <td>Optional. <p>The user password</p><p>Please leave it empty if you don't want to change the password.</p></td>
    </tr>
    <tr>
      <td>email</td>
      <td>string</td>
      <td>Email address associated with this account</td>
    </tr>
    </tbody>
    </table>

    Response:
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "uid": "14",
            "username": "newuser",
            "email": "newaddress@example.com",
            "user_type": "regular"
        }
    }
    ```

* POST `index.php?controller=user&action=login`

    Login a user.

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>user</td>
      <td>string</td>
      <td>The user name</td>
    </tr>
    <tr>
      <td>password</td>
      <td>string</td>
      <td>The account password</td>
    </tr>
    </tbody>
    </table>

    Response 1 (A regular user signed in successfully):

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "uid": "14",
            "user_type": "regular",
            "username": "newuser",
            "email": "newaddress@example.com"
        }
    }
    ```

    Response 2 (The root user signed in sucessfully):

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "uid": -1,
            "user_type": "admin",
            "username": "root",
            "email": "rainyjune@live.cn"
        }
    }
    ```

    Response 3 (A user signed in failed): (a 404 or 401 error will be returned)

    ```
    {
        "statusCode": 404,
        "statusText": "Not Found",
        "response": "Invalid username or password!"
    }
    ```

* POST `index.php?controller=user&action=delete`

    Remove a user permanently, and then receive a list of all users. (Root user only)

    Request:

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>uid</td>
      <td>integer</td>
      <td>The account id</td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": [{
            "uid": 13,
            "username": "jerry",
            "email": "jerry@example.com",
            "user_type": "regular"
        }, {
            "uid": 11,
            "username": "jobs",
            "email": "jobs@example.com",
            "user_type": "regular"
        }, {
            "uid": 10,
            "username": "steve",
            "email": "steve@example.com",
            "user_type": "regular"
        }]
    }
    ```

* POST `index.php?controller=user&action=deleteAll`

    Remove all users permanently.(Root user only)


    Response: 
  
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```

* POST `index.php?controller=user&action=delete_multi`

    Remove multiple users permanently. (Root user only)

    Request:

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>select_uid</td>
      <td>array</td>
      <td>The account ids will be deleted from database.</td>
    </tr>
    </tbody>
    </table>

    Response: 
  
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": [{
            "uid": 18,
            "username": "user4",
            "email": "user4@example.com",
            "user_type": "regular"
        }, {
            "uid": 17,
            "username": "user3",
            "email": "user3@example.com",
            "user_type": "regular"
        }, {
            "uid": 15,
            "username": "user1",
            "email": "user1@example.com",
            "user_type": "regular"
        }]
    }
    ```

* POST `index.php?controller=user&action=logout`

    Logout a user.

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```

* GET `index.php?controller=user&action=getUserInfo`

    Get current user's identity.

    Response 1: (The root user)

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "uid": -1,
            "user_type": "admin",
            "username": "root",
            "email": "rainyjune@live.cn"
        }
    }
    ```


    Response 2: (a regular user)

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "uid": "15",
            "user_type": "regular",
            "username": "user1",
            "email": "user1@example.com"
        }
    }
    ```

    Response 3: (an anonymous user)

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "uid": -1,
            "user_type": "guest",
            "username": "",
            "email": ""
        }
    }
    ```