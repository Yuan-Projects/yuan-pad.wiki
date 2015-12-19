## Comment

A comment is a visitor's response to you site, it will be listed on the index page. YuanPad has built-in anti-spam system to protect your site from being flooded with junk comments.

## What can you do with Comment?

1. GET `index.php?controller=post&action=all`

    Receive a list of all comments

2. GET `index.php?controller=post&action=list&page={pageId}`

    Receive a list of comments by a specified page id. 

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