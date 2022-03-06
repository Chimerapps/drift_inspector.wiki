This plugin/package is being deprecated in favour of a more powerful combined inspector plugin: [flutter local storage inspector](https://github.com/NicolaVerbeeck/flutter_local_storage_inspector).

Follow this guide to replace your old package with the new one and start inspecting your local data!

## Changes to your flutter code:

### Replace in your pubspec.yaml
```yaml
dependencies:
  drift_inspector: ^1.0.0
```
with:
```yaml
dependencies:
  storage_inspector: ^0.1.6
  drift_local_storage_inspector: ^0.1.6
```

### Replace
```dart
final driftInspectorBuilder = DriftInspectorBuilder()
    ..bundleId = 'com.example.text'
    ..icon = 'flutter'
    ..addDatabase('example', database);
final inspector = driftInspectorBuilder.build();

await inspector.start();
```

with:
```dart
final driver = StorageServerDriver(
    bundleId: 'com.example.test',
    icon: '...' // Optional icon to visually identify the server. Base64 png or plain svg string
);

final sqlServer = DriftSQLDatabaseServer(
  id: "1", // A 'random' id for the server, just ensure you don't use the same one in the same project
  name: "SQL server", // Identification name for this database, shown in the plugin UI
  database: driftDb, // Your drift database
);

driver.addSQLServer(sqlServer);

await driver.start();
```

## Changes to your IDE:
Remove the 'Drift Database Inspector' from your plugins and install the 'Local Storage Inspector' plugin instead.