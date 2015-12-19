## Setting API 

All application level settings are accessible via the Settings API.

## What can you do with Setting?

1. POST `index.php?controller=config&action=update`

    Update application Settings.

2. GET `index.php?controller=config&action=show`

    Returns all application settings except admin password and filter words.

3. GET `index.php?controller=config&action=showAll`

    Returns all site configuration except admin password.

4. GET `index.php?controller=config&action=getTranslations`

    Returns translations according to the site language set.


## Endpoints

1. POST `index.php?controller=config&action=update`

    Update application Settings.(Root user only)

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
      <td>board_name</td>
      <td>string</td>
      <td>Optional. <p>Site name.</p></td>
    </tr>
    <tr>
      <td>site_close</td>
      <td>integer</td>
      <td>Optional.<p>Put site into maintenance mode. Available values are:</p><ul> <li><code>0</code> - No</li><li><code>1</code> - Yes</li></ul></td>
    </tr>
    <tr>
      <td>close_reason</td>
      <td>string</td>
      <td>Optional.<p>Message to show visitors when the site is in maintenance mode.</p></td>
    </tr>
    <tr>
      <td>admin_email</td>
      <td>string</td>
      <td>Optional.<p>Email address</p></td>
    </tr>
    <tr>
      <td>copyright_info</td>
      <td>string</td>
      <td>Optional.<p>Copyright message will be displayed in the bottom of front page.</p></td>
    </tr>
    <tr>
      <td>filter_words</td>
      <td>string</td>
      <td>Optional.<p>The bad words list, should be a comma separated string.</p></td>
    </tr>
    <tr>
      <td>valid_code_open</td>
      <td>number</td>
      <td>Required.<p>Enable the Captcha feature. Defaults to <code>0</code>. Available values are:</p><ul> <li><code>0</code> - No</li><li><code>1</code> - Yes</li></ul></td>
    </tr>
    <tr>
      <td>page_on</td>
      <td>number</td>
      <td>Required.<p>Enable the pagination feature on the front page. Available values are:</p><ul> <li><code>0</code> - No</li><li><code>1</code> - Yes</li></ul></td>
    </tr>
    <tr>
      <td>num_perpage</td>
      <td>integer</td>
      <td>Required.<p>Number of comments on the front page</p></td>
    </tr>
    <tr>
      <td>theme</td>
      <td>string</td>
      <td>Required.<p>The default theme, defaults to <code>spa</code>. You can develop your own custom theme.</p></td>
    </tr>
    <tr>
      <td>timezone</td>
      <td>number</td>
      <td>Required.<p>The desired local time and time zone, dates and time throughout the site will be displayed using this time zone.</p><p>Available values are in the arrary: </p><p><code>[0, 1, 2, 3, 3.5, 4, 4.5, 5, 5.5, 5.75, 6, 6.5, 7, 8, 8.75, 9, 9.5, 10, 10.5, 11, 11.5, 12, 12.75, 13, 14, -1, -2, -3, -3.5, -4, -4.5, -5, -6, -7, -8, -9, -9.5, -10, -11, -12]</code> </p></td>
    </tr>
    <tr>
      <td>lang</td>
      <td>string</td>
      <td>Required.<p>The site's default language</p></td>
    </tr>
    <tr>
      <td>password</td>
      <td>string</td>
      <td>optional.<p>The new root user password.</p></td>
    </tr>
    <tr>
      <td>filter_type</td>
      <td>integer</td>
      <td>Required.<p>Text formats define the HTML tags, code, and other formatting that can be used when entering text. Available values:</p> <ul><li><code>1</code>: HTML tags in comments and replies are striped, except the tags you allowed.</li><li><code>2</code>: Special characters in comments and replies will be converted to HTML entities.</li></ul></td>
    </tr>
    <tr>
      <td>allowed_tags</td>
      <td>string</td>
      <td>Optional.<p>A list of HTML tags that can be used in text area.</p></td>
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

2. GET `index.php?controller=config&action=show`

    Returns all application settings except admin password and filter words.

    Response:

    ```
    {
        "statusCode": 200,
        "statusText": "OK",
        "response": {
            "board_name": "test",
            "site_close": "0",
            "close_reason": "Off line now.",
            "admin_email": "rainyjune@live.cn",
            "copyright_info": "Copyright \u00a9 MySite",
            "valid_code_open": "0",
            "page_on": "0",
            "num_perpage": "10",
            "theme": "spa",
            "admin": "root",
            "lang": "en",
            "timezone": "8",
            "filter_type": "1",
            "allowed_tags": "<a><em><strong><cite><code><ul><ol><li><dl><dt><dd>"
        }
    }
    ```

3. GET `index.php?controller=config&action=showAll`

    Returns all site configuration except admin password.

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
            "board_name": "test",
            "site_close": "0",
            "close_reason": "Off line now.",
            "admin_email": "rainyjune@live.cn",
            "copyright_info": "Copyright \u00a9 MySite",
            "filter_words": "fuck",
            "valid_code_open": "0",
            "page_on": "0",
            "num_perpage": "10",
            "theme": "spa",
            "admin": "root",
            "lang": "en",
            "timezone": "8",
            "filter_type": "1",
            "allowed_tags": "<a><em><strong><cite><code><ul><ol><li><dl><dt><dd>"
        }
    }

    ```