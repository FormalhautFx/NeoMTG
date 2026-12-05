# NeoMTG

**A Solid Foundation for Luanti Mods**

NeoMTG is an independent project based on Minetest Game (MTG), designed to provide a solid, modular, and reliable foundation for the Luanti modding ecosystem.

Rather than focusing on creating an entirely new gameplay experience, NeoMTG aims to improve the underlying game structure and provide a well-organized environment for mod development and integration.

The project focuses on code organization, modular architecture, improved assets, bug fixes, security improvements, and expanded compatibility with third-party mods.

Its primary goal is to make Minetest Game a more dependable and extensible foundation for both players and mod developers.

## Features and Goals

- **Modular Architecture:** Organize gameplay systems into independent, maintainable components.
- **Reliable Foundation:** Provide consistent and well-structured systems for third-party mods.
- **Improved Compatibility:** Improve interoperability with popular mods and ecosystems, including Techage, Everness, and Ethereal.
- **Code Refactoring:** Improve code organization, readability, and maintainability.
- **Modernized Assets:** Introduce improved textures, models, sounds, and other game resources.
- **Bug Fixes:** Address existing issues and improve overall stability.
- **Security Improvements:** Review existing code and reduce potential security issues.
- **Developer-Friendly Structure:** Make it easier to extend the game and develop mods on top of it.

NeoMTG is an independent community project based on Minetest Game. It is not an official continuation of the original project.

## Release Channels

NeoMTG follows a stable-release development model rather than a single rolling-release model.

The project maintains two main development channels:

### Stable

The Stable channel is the recommended version for regular gameplay and mod development.

- Receives tested and approved changes.
- Prioritizes reliability and compatibility.
- Includes bug fixes and improvements considered ready for release.
- Does not automatically receive every ongoing development change.

Stable releases will be identified through version tags.

### Nightly

The Nightly channel contains the latest ongoing development.

- Receives new features and code changes before Stable.
- May include experimental features and incomplete implementations.
- Can contain bugs or introduce breaking changes.
- Is intended for testing and development rather than regular gameplay.

Changes from Nightly may eventually be incorporated into Stable after testing and review.

## Installation

### ContentDB

Once published on ContentDB:

- Content > Browse Online Content
- Search for "NeoMTG".
- Click Install.

The Stable channel is intended to be the recommended ContentDB release.

### Manually

Download and extract the repository archive, rename the extracted folder to `neomtg`, and place it inside your Luanti games directory.

On GNU/Linux, the user-specific game directory is typically located in:

`~/.minetest/games/`

The exact location may vary depending on your Luanti installation.

### Using Git

To clone the Stable channel:

```bash
git clone --branch stable <repository-url> neomtg
```

To clone the Nightly channel:

```bash
git clone --branch nightly <repository-url> neomtg
```

To update an existing installation, enter the repository directory and run:

```bash
git pull
```

Make sure you are on the intended branch before updating.

The Luanti engine can be found at [GitHub](https://github.com/luanti-org/luanti).

For further information or help, see: [Installing Mods](https://wiki.luanti.org/Installing_Mods).

## Compatibility

NeoMTG is developed for the Luanti engine.

The project aims to maintain compatibility with stable engine releases while improving interoperability with third-party mods.

Compatibility with individual mods may vary depending on their requirements and the APIs they use.

Supported engine versions and known compatibility information will be documented as development progresses.

