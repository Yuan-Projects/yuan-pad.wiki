## IP Filter

YuanPad uses IP Filter to block IPs which were abused to send junk comments, IP filter is an important part of the anti-spam system.

## What can you do with IP Filter?

1. GET `index.php?controller=badip&action=list`

    Receive a list of all IPs in the black list.

2. POST `index.php?controller=badip&action=create`

    Add an IP address to the black list.

3. POST `index.php?controller=badip&action=update`

    Remove one or more IPs from the black list.

## Endpoints
 
1. GET `index.php?controller=badip&action=list`

    Receive a list of all IPs in the black list.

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
        "response": [{
            "ip": "192.168.1.251"
        }, {
            "ip": "192.168.1.15"
        }]
    }
    ```

2. POST `index.php?controller=badip&action=create`

    Add an IP address to the black list, and receive the list of all blocked IPs.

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
      <td>ip</td>
      <td>string</td>
      <td>Required.<p>The IP address to be added into the black list</p></td>
    </tr>
    </tbody>
    </table>

    Response: 
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": [{
            "ip": "210.78.137.46"
        }]
    }
    ```

3. POST `index.php?controller=badip&action=update`

    Remove one or more IPs from the black list.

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
      <td>select_ip</td>
      <td>array</td>
      <td>Required.<p>The IP addresses to be removed from the black list</p></td>
    </tr>
    </tbody>
    </table>

    Response: 
    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": [{
            "ip": "192.168.1.54"
        }]
    }
    ```