## Reply

A reply is a statement issued by the root user in response to a comment. Only the root user is allowed to reply a comment, and only one reply is allowed for each comment, but you can modify and remove it.

## What can you do with Reply?

1. POST `index.php?controller=reply&action=create`

    Create a new Reply.

2. POST `index.php?controller=reply&action=update`

    Modify an existing Reply.

3. GET `index.php?controller=reply&action=show&mid={mid}`

    Receive a single Reply.

4. POST `index.php?controller=reply&action=delete`

    Remove a Reply.

5. POST `index.php?controller=reply&action=deleteAll`

    Remove all Replies.

## Endpoints


1. POST `index.php?controller=reply&action=create`

    Create a new Reply.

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
      <td>content</td>
      <td>string</td>
      <td>Required. <p>The reply body</p></td>
    </tr>
    </tbody>
    </table>

    Response: (TODO)
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```


2. POST `index.php?controller=reply&action=update`

    Update an existing Reply.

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
      <td>Required. <p>The Comment ID of the reply</p></td>
    </tr>
    <tr>
      <td>content</td>
      <td>string</td>
      <td>Required. <p>The reply body</p></td>
    </tr>
    </tbody>
    </table>

    Response: (TODO)
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```

3. GET `index.php?controller=reply&action=show&mid={mid}`

    Receive a single Reply.

    Request:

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
      <td>Required. <p>The Comment ID of the reply</p></td>
    </tr>
    </tbody>
    </table>

    Response: 
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "rid": "1",
            "pid": "11",
            "content": "reply 2.~~~~~~",
            "r_time": "1450496033"
        }
    }
    ```

4. POST `index.php?controller=reply&action=delete`

    Remove a Reply.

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
      <td>Required. <p>The Comment ID of the reply</p></td>
    </tr>
    </tbody>
    </table>

    Response: (TODO)
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```

5. POST `index.php?controller=reply&action=deleteAll`

    Remove all Replies.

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

    Response: (TODO)
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": []
    }
    ```