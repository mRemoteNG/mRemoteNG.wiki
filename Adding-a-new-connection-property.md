# Overview
This page will step you through the process of adding a new connection property. This document may naturally become outdated as the code evolves, and more or less work may be necessary. However, this should at least give you a rough checklist to guide you in your development.

# Steps
1. Add your new property to the `AbstractConnectionRecord` class
1. Add an inheritance property to the `ConnectionInfoInheritance` class
1. Add your property and inheritance property to `mRemoteV1/Properties/Settings.settings`. Follow the existing naming scheme.
   - `ConDefault___` (example: `ConDefaultRedirectClipboard`)
   - `InhDefault___` (example: `InhDefaultRedirectClipboard`)
1. Update the appropriate "SetDefault..." method in the `ConnectionInfo` class.
1. Add localization strings for the property and its description in `mRemoteV1/Resources/Language/Language.resx`
   - If you are multilingual, consider adding translations for any language you can.
1. If your property is intended to control the functionality of a particular protocol or set of protocols, update the appropriate files in the `mRemoteNG/Connection/Protocol` namespace.
1. Update all serializers/deserializers in the `mRemoteNG.Config.Serializers.ConnectionSerializers` namespace (Xml, Csv, Database)
1. Update any imports/exports in the `mRemoteNG.Config.Serializers.ConnectionSerializers` namespace that should know about your property. Examples:
   - `RemoteDesktopConnectionManagerImporter`
   - `ActiveDirectoryImporter`
