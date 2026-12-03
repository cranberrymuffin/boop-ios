## Debugging Tips

### Build Errors

**"Cannot expand accessor macro":**
- Check all `@Model` classes for `let` declarations
- Change to `var` even if value is logically immutable

**"Ambiguous use of 'colorName'":**
- A manual `static let` on `Color` conflicts with the auto-generated accessor from the asset catalog color set
- Remove the manual definition — the asset catalog auto-generates `Color.tokenName` accessors

**"No such file or directory":**
- Ensure you're running `xcodebuild` from the directory containing `.xcodeproj`
- Use `cd ..` if you're in the `boop-ios/` source folder

**Code signing errors:**
- Check Team ID in Xcode project settings
- Ensure automatic signing is enabled
- Use `-allowProvisioningUpdates` flag for command-line builds

### Runtime Issues

**SwiftData not updating:**
- Verify `@Query` is used in view for reactive reads
- Check that models are inserted/updated via repository methods (which auto-save)
- Ensure container includes all model types in schema
- Ensure repositories are initialized with the container in `boop_iosApp.swift`

**BLE not discovering:**
- Must use physical device (simulator has limited BLE)
- Check Bluetooth permissions in Settings
- Verify both devices are running the app
- Ensure `BluetoothManager` is properly initialized

**UWB ranging not working:**
- Requires two iPhone 11+ devices
- Devices must be connected via BLE first
- Check that UWB tokens are exchanged
- Verify `NISession` delegate is set
