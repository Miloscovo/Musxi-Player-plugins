# Musxi-Player-plugins

Official optional extensions for Musxi Player.

## Dynamic wallpaper

The renderer and its build tools live in [plugins/dynamic-wallpaper](plugins/dynamic-wallpaper).
Run `npm ci` and `npm run build` in that directory. On Windows, sign the build with
`./scripts/new-webwallgl-package.ps1 -Version <version> -MinHostVersion <host> -ProtectedSigningKey -SigningKey <key-path> -Output webwallgl.zip`.

Publish the signed ZIP in a stable Release whose tag and title both use
`dynamic-wallpaper-v<version>`. After publishing, update the plugin's
`latest-stable.txt` on main to that tag. The player resolves this file independently
of other extensions. The original signed 1.0.0 archive includes its exact build sources.
