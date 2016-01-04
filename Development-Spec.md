### Features

- Provide system-wide updates via OSTree
- Provide access to the OSTree rollback feature?
- Provide access to browsing apps in the official Papyros xdg-app repository
  - I believe app icons/descriptions/etc comes from (or will come from) appstream data.
- Install apps from the official xdg-app repository
- View installed xdg-apps from the official repository, third-party repositories, and single-file bundles
- Uninstall xdg-apps from the official repository, third-party repositories, and single-file bundles

### Development plan

- Build a Qt library around OSTree
- Build a Qt library around xdg-app
- Build a nice QML frontend using qml-material