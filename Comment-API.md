## Comment

A comment is a visitor's response to you site, it will be listed on the index page. YuanPad has built-in anti-spam system to protect your site from being flooded with junk comments.

## What can you do with Comment?

1. GET `index.php?controller=post&action=all`

    Receive a list of all Comments

2. GET `index.php?controller=post&action=list&page={pageId}`

    Receive a list of Comments by a specified page id. 

3. POST `index.php?controller=post&action=create`

    Create a new Comment.

4. POST `index.php?controller=post&action=update`

    Modify an existing Comment.

5. GET `index.php?controller=post&acton=show&mid={commentId}`

    Receive a single Comment.

6. POST `index.php?controller=post&action=delete`

    Remove a Comment.

7. POST `index.php?controller=post&action=delete_multi_messages`

    Remove multiple Comments.

8. POST `index.php?controller=post&action=deleteAll`

    Remove all Comments.

## Endpoints

1. GET `index.php?controller=post&action=all`

    Receive a list of all comments. (Root user only)

    Request:

    <table>
    <thead>
    <tr>
      <th>Request Header</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>RequestVerificationToken</td>
      <td>string</td>
      <td>Required</td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "total": 3,
            "comments": [{
                "id": 8,
                "ip": "::1",
                "uid": null,
                "uname": "test1",
                "post_content": "test 1 comments.",
                "time": "12-19 10:22",
                "reply_id": null,
                "reply_content": "",
                "reply_time": "01-01 08:00",
                "b_username": null
            }, {
                "id": 7,
                "ip": "::1",
                "uid": null,
                "uname": "anonymous",
                "post_content": "hello, world!",
                "time": "12-19 10:22",
                "reply_id": null,
                "reply_content": "",
                "reply_time": "01-01 08:00",
                "b_username": null
            }, {
                "id": 6,
                "ip": "::1",
                "uid": "0",
                "uname": "root",
                "post_content": "vvvvvv",
                "time": "12-17 16:21",
                "reply_id": null,
                "reply_content": "",
                "reply_time": "01-01 08:00",
                "b_username": null
            }]
        }
    }
    ```

2. GET `index.php?controller=post&action=list`

    Receive a list of comments by a specified page id. 

    Request:

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>page</td>
      <td>integer</td>
      <td>Optional.<p>The page id, defaults to <code>0</code></p></td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "total": 3,
            "comments": [{
                "id": 8,
                "ip": "::1",
                "uid": null,
                "uname": "test1",
                "post_content": "test 1 comments.",
                "time": "12-19 10:22",
                "reply_id": null,
                "reply_content": "",
                "reply_time": "01-01 08:00",
                "b_username": null
            }, {
                "id": 7,
                "ip": "::1",
                "uid": null,
                "uname": "anonymous",
                "post_content": "hello, world!",
                "time": "12-19 10:22",
                "reply_id": null,
                "reply_content": "",
                "reply_time": "01-01 08:00",
                "b_username": null
            }]
        }
    }
    ```

3. POST `index.php?controller=post&action=create`

    Create a new comment.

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
      <td>Required. <p>The user name</p></td>
    </tr>
    <tr>
      <td>content</td>
      <td>string</td>
      <td>Required. <p>The comment body</p></td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "insert_id": 9
        }
    }
    ```

4. POST `index.php?controller=post&action=update`

    Update an existing Comment. (Root user only)

    Request:

    <table>
    <thead>
    <tr>
      <th>Request Header</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>RequestVerificationToken</td>
      <td>string</td>
      <td>Required</td>
    </tr>
    </tbody>
    </table>

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>mid</td>
      <td>integer</td>
      <td>Required. <p>The Comment ID</p></td>
    </tr>
    <tr>
      <td>update_content</td>
      <td>string</td>
      <td>Required.<p>The Comment body</p></td>
    </tr>
    </tbody>
    </table>

    Response:(TODO)

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```

5. GET `index.php?controller=post&acton=show`

    Receive a single Comment by its ID.

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>mid</td>
      <td>integer</td>
      <td>Required. <p>The Comment ID</p></td>
    </tr>
    </tbody>
    </table>

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "response": {
                "pid": "9",
                "uid": null,
                "uname": "anonymous",
                "content": "hello, world!",
                "post_time": "1450492722",
                "ip": "::1"
            }
        }
    }
    ```

6. POST `index.php?controller=post&action=delete`

    Remove a Comment. (Root user only)

    Request:

    <table>
    <thead>
    <tr>
      <th>Request Header</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>RequestVerificationToken</td>
      <td>string</td>
      <td>Required</td>
    </tr>
    </tbody>
    </table>

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>mid</td>
      <td>integer</td>
      <td>Required. <p>The Comment ID</p></td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```

7. POST `index.php?controller=post&action=delete_multi_messages`

    Remove multiple Comments. (Root user only)

    Request:

    <table>
    <thead>
    <tr>
      <th>Request Header</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>RequestVerificationToken</td>
      <td>string</td>
      <td>Required</td>
    </tr>
    </tbody>
    </table>

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>select_mid</td>
      <td>array</td>
      <td>Required. <p>The Comment IDs</p></td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```

8. POST `index.php?controller=post&action=deleteAll`

    Remove all Comments. (Root user only)

    Request:

    <table>
    <thead>
    <tr>
      <th>Request Header</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>RequestVerificationToken</td>
      <td>string</td>
      <td>Required</td>
    </tr>
    </tbody>
    </table>

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```
