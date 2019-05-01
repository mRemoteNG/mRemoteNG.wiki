# Overview
This page will step you through the process of adding a new connection property. This document may naturally become outdated as the code evolves, and more or less work may be necessary. However, this should at least give you a rough checklist to guide you in your development.

# Steps
1. Add localization strings for the property and its description in `mRemoteV1/Resources/Language/Language.resx`
   - If you are multilingual, consider adding translations for any language you can.
1. Add your new property to the `AbstractConnectionRecord` class
1. Add an inheritance property to the `ConnectionInfoInheritance` class
1. Add your property and inheritance property to `mRemoteV1/Properties/Settings.settings`. Follow the existing naming scheme.
   - `ConDefault___` (example: `ConDefaultRedirectClipboard`)
   - `InhDefault___` (example: `InhDefaultRedirectClipboard`)
1. Update the appropriate `SetDefault___` method in the `ConnectionInfo` class.
1. If your property is intended to control the functionality of a particular protocol or set of protocols, update the appropriate files in the `mRemoteNG/Connection/Protocol` namespace.
1. Update all serializers/deserializers in `mRemoteV1/Config/Serializers/ConnectionSerializers` (Xml, Csv, Database)
   - Create or update the appropriate xml schema in `mRemoteV1/Schemas`
   - Create or update a database migration class in `mRemoteV1/Config/Serializers/Versioning`
   - When updating the database, you will need to update the database creation script `mRemoteV1/Resources/Help/SQLScript.txt`
1. Update any imports/exports in `mRemoteV1/Config/Serializers/ConnectionSerializers` namespace that should know about your property. Examples:
   - `RemoteDesktopConnectionManagerImporter`
   - `ActiveDirectoryImporter`
1. Update the `ShowHideGridItems()` method in the `mRemoteV1/UI/Window/ConfigWindow` class. This class controls which properties are visible in the config window. If your property is only meant for certain protocols, be sure the hide your property when any other protocol is shown.
1. Update relevant tests

# Examples
Here are a few example PRs to show what an implementation of a new property might look like:
- https://github.com/mRemoteNG/mRemoteNG/pull/951