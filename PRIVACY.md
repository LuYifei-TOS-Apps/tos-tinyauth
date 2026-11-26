# Tinyauth on TOS privacy policy

The NAS administrator operates the instance and controls its user configuration, proxy integration, logging and backups.

## Processing and storage

The app processes usernames, local password hashes, login attempts, session tokens and proxy request attributes to decide whether a user can access a configured service. The app issues a browser session cookie. Its SQLite sessions and credential configuration live in the Docker volume mounted at `/data`. Initial setup generates a password file only readable by the service account or administrators with Docker access. Docker logs may contain login outcomes, usernames, timestamps and client addresses.

## Sharing and external services

The package runs local sign-in and disables the optional version analytics. An authorized reverse proxy receives an access decision and can be configured to forward selected identity headers to protected services. Optional operator-configured OAuth or LDAP providers exchange identity and session information with the configured destination. Installation and updates can contact the TOS platform, GitHub Releases and GitHub Container Registry for packages and images.

## Retention and data requests

Sessions expire according to the app's configuration. Users can sign out to end a session and remove site cookies. The administrator manages local user configuration, deletes stored data if needed, and controls log and backup retention. Review volume options before uninstalling. Contact the administrator for access, correction, or deletion of instance data.

Use TLS and secure cookies for production access, and prevent direct access to protected origins. Report package issues in the repository without private identity attributes, passwords or session tokens.
