# Roadmap

## Veyon 4.1.x (Q2/2018)

* Core
  * Add module for encrypting/decrypting internal configurable passwords such as VNC server and LDAP server passwords (#87)
  * Extend plugin API by method for updating settings between versions
  * Move more platform-specific code from core to platform plugins
* Master
  * Support for custom sort order of computers (#126)
  * Use existing connection for remote control to gain immediate access (#123)
  * Configurable update interval
* Local data plugin
  * Add CLI support
  * Add CSV import support
* LDAP/AD plugin
  * Add support for secondary LDAP server (#134)
  * Encrypt LDAP server password in settings
  * Use standard-conform LDAP filters (do not omit round brackets)
  * Add support for LDAPS/TLS (#77)
* Desktop services plugin
  * Run program feature: allow to configure predefined programs available in a sub menu
* Remote control
  * Allow configuration of customized keyboard shortcuts
* User session control plugin
  * Add support for remote user logon (Windows only)
* Veyon Control:
  * Add "auth" plugin allowing to configure authentication method, e.g. create key pair or import public key (#190)
  * Automatic elevation for operations requiring higher priviledges

## Veyon 4.0.x (Q3/2017)

* Current stable release series receiving only bug fixes
* Relaunch as "Veyon"
* Rewritten core architecture with support for plugins
* Completely revised Master application 
* New CLI (command line interface) tool for automating common operations
* Full support for LDAP/AD integration
* Fine-grained computer access control via access control rules
* Improved demo mode stability and performance
* Full support for Windows 7, 8 and 10