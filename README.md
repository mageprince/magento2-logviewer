# Magento 2 Log Viewer

<p>
<a href="https://packagist.org/packages/mageprince/module-log-viewer"><img src="https://img.shields.io/packagist/v/mageprince/module-log-viewer?style=for-the-badge&logo=packagist&logoColor=F28D1A&label=packagist&color=2F7FC1" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/mageprince/module-log-viewer/stats"><img src="https://img.shields.io/packagist/dt/mageprince/module-log-viewer?style=for-the-badge&logo=packagist&logoColor=white&label=downloads&color=D4B53A" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/mageprince/module-log-viewer/stats"><img src="https://img.shields.io/packagist/dm/mageprince/module-log-viewer?style=for-the-badge&label=monthly&color=D4B53A" alt="Monthly Downloads"></a>
<a href="https://www.gnu.org/licenses/gpl-3.0"><img src="https://img.shields.io/badge/license-GPL--3.0-232F3E?style=for-the-badge" alt="License: GPL-3.0"></a>
<a href="https://business.adobe.com/products/magento/magento-commerce.html"><img src="https://img.shields.io/badge/magento-2.4-6CB83A?style=for-the-badge" alt="Magento 2.4"></a>
<a href="https://mage-os.org/"><img src="https://img.shields.io/badge/mage--os-compatible-F26322?style=for-the-badge" alt="Mage-OS compatible"></a>
</p>

Mageprince Log Viewer is a powerful admin utility that allows you to manage, monitor, and debug log files directly from the Magento Admin Panel — without needing to access the server or filesystem.

<img src="https://github.com/mage-os.png?size=40" height="20" align="top" alt="Mage-OS"/> **Mage-OS compatible** – supports Mage-OS as well as Magento Open Source and Adobe Commerce.

# ✨ Key Features

### Log File List
- Browse all log files in `var/log/` directly from the admin panel
- Search log files by filename
- Sort by filename, file size, or last modified time
- Pagination support for large log directories

### Log Viewer
- View the latest log lines with configurable line count
- **Load Previous Logs** — paginate backwards through the file without loading it all at once
- **Live Log** — auto-refreshes every 3 seconds to tail new entries in real time
- **Wrap Lines** toggle for better readability of long lines
- **Clear Log** — clears the current view without affecting the file on disk

### Full-File Search
- Search across the **entire log file**, not just the visible lines — works on files of any size (including multi-GB logs)
- Returns the last 20 matching lines; click **Load Previous Logs** to page through earlier results

### File Operations
- **Download** log files directly from the admin
- **Truncate** (clear file content) with confirmation prompt
- Role-based access control — download and delete can be independently restricted per admin role

### ⚙️ Admin Configuration (`Stores → Configuration → MagePrince → Log Viewer`)
| Setting | Description |
|---|---|
| Enable | Toggle the entire module on or off |
| Lines to Show | Number of lines tailed per view (default 500) |
| Items Per Page | Log file list page size (default 10) |
| Default Sort Column | `name`, `size`, or `mod_time` |
| Default Sort Direction | `asc` or `desc` |
| Allow Delete | Show or hide the Truncate button |
| Allow Download | Enable or disable file download |

### 🔒 Security
- Path traversal prevention — all file access is validated against `var/log/` using real path resolution
- Search query sanitisation — null bytes and control characters stripped before regex matching
- Role-based ACL with four granular resources: View, Download, Delete, Settings

# 🚀 Installation Instructions

### 1. Install via Composer (Recommended)

```bash
composer require mageprince/module-log-viewer
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy
```

### 2. Manual Installation

Copy the contents of this repository to `app/code/Mageprince/LogViewer`, then run:

```bash
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy
```

# 🤝 Contribution

Want to contribute to this extension? The quickest way is to <a href="https://help.github.com/articles/about-pull-requests/">open a pull request</a> on GitHub.

# 🛠 Support

If you encounter any problems or bugs, please <a href="https://github.com/mageprince/magento2-logviewer/issues">open an issue</a> on GitHub.

# 📸 Screenshots

<img width="3412" height="2164" alt="image" src="https://github.com/user-attachments/assets/af38b037-7841-48dd-9830-6d9030cfc0ba" />
<img width="3400" height="2154" alt="image" src="https://github.com/user-attachments/assets/d9ed8946-e27d-46a9-b808-1ff90c3e718e" />
