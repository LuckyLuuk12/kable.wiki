# Features

Kable provides comprehensive Minecraft launcher functionality with advanced customization options.

## Account Management

### Multi-Account Support
- **Microsoft Accounts** - OAuth authentication with automatic token refresh
- **Multiple Profiles** - Switch between accounts instantly
- **Offline Mode** - Play without internet (cached credentials)
- **Account Persistence** - Encrypted token storage
- **Auto-Refresh** - Background token renewal prevents re-login

### Account Features
- View account details (username, UUID, avatar)
- Manage multiple accounts simultaneously
- Quick account switching in navbar
- Automatic skin fetching from Mojang servers

## Installation Management

### Create & Manage Installations
- **Unlimited Installations** - Create as many as needed
- **Version Selection** - Any Minecraft version (1.0+)
- **Mod Loader Support** - Fabric, Forge, Quilt, NeoForge, OptiFine, Iris
- **Custom Names & Icons** - Personalize each installation
- **Last Played Tracking** - Quick access to recent installations
- **Quick Launch** - One-click launch from homepage

### Installation Configuration
- **Game Directory** - Separate or shared directories per installation
- **Memory Allocation** - Custom RAM settings (512MB - system max)
- **JVM Arguments** - Advanced Java parameters
- **Resolution** - Custom window width/height
- **Version Override** - Force specific Minecraft versions

### Automatic Detection
- **Existing Profiles** - Imports from official launcher
- **Mod Loaders** - Auto-detects Fabric, Forge, Quilt, NeoForge
- **Version Parsing** - Reads version from JSON manifests
- **Icon Extraction** - Uses installation-specific icons

## Mod Management

### Per-Installation Mod Directories
- **Dedicated Folders** - Each installation has separate mods folder
- **Dynamic Symlinks** - Mods automatically linked when launching
- **Conflict Prevention** - No mod version conflicts between installations
- **Easy Organization** - Browse mods per installation

### Mod Browser (Modrinth Integration)
- **Search & Filter** - Find mods by name, category, loader, version
- **Direct Downloads** - Install mods with one click
- **Version Selection** - Choose specific mod versions
- **Dependency Detection** - Warns about required mods
- **Auto-Update Checks** - See when new mod versions are available

### Installed Mod Management
- View all installed mods per installation
- Enable/disable mods without deleting
- Delete mods with confirmation
- See mod metadata (version, loader, description)

## Shader Management

### Shader Pack Support
- **Dedicated Folders** - Separate shaders per installation
- **Dynamic Symlinks** - Shaders linked when launching
- **Modrinth Browser** - Download shaders directly
- **Version Compatibility** - Filter by Minecraft version
- **Gallery Preview** - View screenshots before download

### Shader Features
- Install shaders from Modrinth
- Manage installed shaders per installation
- Enable/disable shaders
- View shader details and screenshots

## Resource Pack Management

### Resource Pack Support
- **Dedicated Folders** - Separate resource packs per installation
- **Dynamic Symlinks** - Resource packs linked when launching
- **Modrinth Browser** - Download resource packs directly
- **Version Filtering** - Compatible packs only
- **Gallery Preview** - Preview screenshots

### Resource Pack Features
- Install resource packs from Modrinth
- Manage packs per installation
- Enable/disable packs
- View pack details

## Advanced Features

### Symlink Management (Advanced Page)
- **Custom Symlinks** - Create manual file/folder links
- **Installation-Specific** - Symlinks only active for chosen installation
- **Global Symlinks** - Always-active symlinks for all installations
- **Persistent Storage** - Custom symlinks saved in config
- **Visual Management** - Table view with edit/disable/remove controls
- **Automatic Detection** - Shows all symlinks in `.minecraft` folder

### Symlink Features
- Create file or folder symlinks
- Set source path and destination parent folder
- Assign to specific installation or make global
- Edit existing symlinks (change paths or installation)
- Disable without deleting
- Automatic cleanup on installation switch

### Logging System
- **Comprehensive Logs** - All launcher operations logged
- **Log Levels** - Debug, Info, Warning, Error
- **Separate Window** - Optional dedicated log viewer
- **Persistent History** - Logs saved to disk
- **Searchable** - Find specific log entries
- **Export Logs** - Save for bug reports

### Settings & Customization

#### General Settings
- Default installation selection
- Memory allocation defaults
- Game close behavior (keep launcher open/close/minimize)
- Launch behavior (minimize launcher during game)

#### Appearance Settings
- Theme selection (light/dark/auto)
- Custom CSS injection
- Icon pack selection (emoji/svg/font-awesome)
- UI scaling

#### Content Settings
- Enable/disable mods browser
- Enable/disable shaders browser
- Enable/disable resource packs browser
- Content source preferences

#### Network Settings
- Download timeout configuration
- Concurrent download limits
- Proxy support (planned)

#### Logging Settings
- Log level selection (Debug/Info/Warning/Error)
- Separate log window toggle
- Log retention period
- Max log file size

#### Advanced Settings
- Show advanced features page toggle
- Custom key-value settings storage
- Developer mode (planned)

## Cross-Platform Support

### Windows
- Full feature support
- Native symlinks (requires admin on old Windows)
- File dialogs native Windows picker
- Auto-updater (MSI installer)

### macOS
- Full feature support
- Native symlinks (no special permissions)
- File dialogs native macOS picker
- DMG distribution

### Linux
- Full feature support
- Native symlinks
- File dialogs GTK/Qt picker
- Multiple formats (.deb, .tar.gz, AppImage planned)

## Security & Privacy

### No Data Collection
- **No telemetry** - Zero analytics or tracking
- **No ads** - Clean, ad-free experience
- **No user data storage** - Only local configs

### Network Activity
Network requests **only** for:
- Microsoft/Mojang authentication
- Modrinth API (mod/shader/resource pack browsing)
- Minecraft version manifests
- Mod/shader/resource pack downloads

### Data Storage
All data stored **locally** in `.minecraft/kable/` directory


See something missing? [Request a feature](https://github.com/LuckyLuuk12/kable/discussions) on GitHub.