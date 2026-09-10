# Initial Setup

_First Setup using wizard._

    Access the application in your browser

    Complete the setup wizard:

        Choose your app name (replaces "YourFamily" in the header)

        Create an admin account

        Set a family code for new registrations

        Configure optional features (MotoGP tab)

----------------
# Settings
_All settings can be changed later in admin tab._
Admin Features

    User Management: Create, edit, and delete family member accounts

    App Settings: Change app name, admin password, family code

    Feature Toggles: Enable/disable MotoGP tab

    Network Links: Manage quick links to local services

Data Storage

    All data is stored in data.json (SQLite database)

    No external network connections

    Automatic database initialization

    Data persists between restarts

Security

    Local Only: No external network traffic

    Family Code Protection: Prevents unauthorized registrations

    Admin Controls: Secure admin panel with password protection

    Data Isolation: Each family's data is completely separate

_RE-INSTALL: Just delete data.json and refresh the page. Attention: All data will be deleted._