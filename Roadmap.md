# Roadmap

## Veyon 4.1.x

* Core module for encrypting/decrypting internal configurable passwords such as VNC server and LDAP server passwords (#87)
* Extend plugin API by method for updating settings between versions
* Move more platform-specific code from core to platform plugins
* Master
  * Support for custom sort order of computers (#126)
  * Use existing connection for remote control
* Local data plugin
  * Add CLI support
  * Add CSV import support
* LDAP/AD plugin
  * Add support for secondary LDAP server (#134)
  * Encrypt LDAP server password in settings
  * Use standard-conform LDAP filters (do not omit round brackets)
  * Add support for LDAPS/TLS (#77)

## Veyon 4.0.x

* Rewritten core architecture with support for plugins
* Completely revised Veyon Master 
* New CLI (command line interface) tool for automating common operations
* Full support for LDAP/AD integration
* Fine-grained computer access control via access control rules
* Heavily improved demo mode
* Full support for Windows 7, 8 and 10