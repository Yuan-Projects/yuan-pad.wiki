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

