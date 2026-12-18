# Mobile Cockpit releases

Mobile Cockpit is a VS Code extension that gives a VS Code Remote Tunnel a phone-sized control panel.

This repository only hosts the installable `.vsix` files and their release notes. Each release lists the SHA-256 of
its file. The extension's built-in **Update** button reads the latest release here, checks the SHA-256 and installs it.
To install by hand: download the `.vsix` from the newest release and run `code --install-extension <file>.vsix`.
