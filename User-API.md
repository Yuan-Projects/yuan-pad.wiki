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
  <tr><th>Property</th><th>Description</th></tr>
</thead>
<tbody>
  <tr>
    <td>uid</td>
    <td>The account id</td>
  </tr>
  <tr>
    <td>user_type</td>
    <td>The type of the account is:  
<ul>
<li>admin - The root user.
<li>regular - A regular account.
<li>guest - An anonymous account.
</ul>
</td>
  </tr>
</tbody>
</table>