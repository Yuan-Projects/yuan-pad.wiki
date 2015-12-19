

* POST `index.php?controller=search`

    <table>
    <thead>
    <tr>
      <th>Query String Parameter</th><th>Type</th><th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>s</td>
      <td>string</td>
      <td>Required. <p>The search keyword</p></td>
    </tr>
    </tbody>
    </table>

    Response:
   
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "comments": [{
                "id": "11",
                "ip": "192.168.1.54",
                "uid": null,
                "uname": "anonymous2",
                "post_content": "hello 22",
                "time": "1450496003",
                "reply_content": null,
                "reply_time": null,
                "b_username": null
            }, {
                "id": "10",
                "ip": "210.78.137.46",
                "uid": null,
                "uname": "anonymous1",
                "post_content": "hello",
                "time": "1450495995",
                "reply_content": null,
                "reply_time": null,
                "b_username": null
            }],
            "total": 2
        }
    }
    ```

    Or:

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