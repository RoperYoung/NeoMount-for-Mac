<p align="center"><img src="assets/icon.png" width="112" alt="NeoMount"></p>
<h1 align="center">NeoMount</h1>
<p align="center">Your network drives, one click away.</p>
<p align="center">
  <a href="https://github.com/RoperYoung/NeoMount-for-Mac/releases/download/v1.10.13/NeoMount-1.10.13-arm64.dmg"><strong>Download NeoMount 1.10.13 (35)</strong></a> ·
  <a href="https://github.com/RoperYoung/NeoMount-for-Mac/releases">Release notes</a> ·
  <a href="README.md">简体中文</a>
</p>
<p align="center">macOS 13+ · Apple Silicon · Free to use · English & Chinese</p>

Keep your NAS, shared folders and remote servers in one place. Click **Browse**, enter your password when prompted, then select several folders at once and open each drive separately in Finder. Close the main window and NeoMount stays in the menu bar.

### Full connection manager

<p align="center"><img src="assets/main-en.jpg" width="900" alt="NeoMount running on macOS"></p>

Filter by protocol in the sidebar or search by name and server address. The button beside the page title collapses the sidebar to a column of icons.

### Menu bar

<p align="center"><img src="assets/menubar-1.10.10-en.png" width="400" alt="NeoMount menu bar panel"></p>

The badge on the menu bar icon shows how many drives are connected. You can hide it in Preferences. Click the icon to switch individual drives on or off, or open a connected drive in Finder. Add a connection or open the full manager from the bottom row. The More menu gives quick access to auto-reconnect, retry intervals and appearance.

### Connect and manage

- NeoMount supports **SMB, WebDAV, FTP, SFTP and NFS**. Enter a path directly or browse the server.
- Open **Quick setup → Help** for sample URLs and eight-field templates. You can also copy an AI prompt to format server details without passwords, then paste the result and click **Parse**. Enter passwords locally.
- Choose a retry interval of 15 seconds, 30 seconds, 1 minute or 5 minutes. Drives you disconnect manually stay paused after relaunch, wake and network recovery.
- If a drive becomes unavailable, click **Reconnect**. NeoMount first tries to unmount the old volume and leaves busy disks mounted.
- The menu bar and Preferences show available updates. Allow macOS notifications to open release notes directly from a notification.

### Add a connection

<p align="center"><img src="assets/form-en.jpg" width="448" alt="Add Connection after parsing a sample WebDAV address"></p>

#### Mount several folders at once

1. Click **Add Connection**, choose a protocol and enter the host and username if required. **Leave Path blank** and click **Browse** to see available folders. You can also enter a starting path before browsing.
2. Check folders on the same server using the same account. Click the arrow on the right to open a subfolder. Your selections stay checked as you navigate or filter the list. Check **Current Folder** to include the folder you're viewing.
3. Open **Selected** to review full paths. Click × to remove an item, then click **Choose**. You can browse inside folders marked **Already added**, but you cannot add them twice.
4. For multiple folders, enter an optional **Prefix** or leave it blank to use folder names. NeoMount numbers duplicate names automatically. Click **Save & Connect** to mount the drives or **Save Only** to connect later.

For example, selecting <code>/Photos</code> and <code>/Backup/Photos</code> with the prefix “Home” creates “Home · Photos” and “Home · Photos (2)”.

You can disconnect, retry, edit or remove each connection independently. Enter the password once and NeoMount saves it separately for each connection. Updating one copy leaves the others unchanged. When editing an existing connection, choose one folder.

#### Passwords when browsing

For SMB, WebDAV, FTP and SFTP, **Browse** prompts for a password if you leave it blank and the connection has no matching saved password. If the server allows it, you can choose to continue without a password for SMB, WebDAV or FTP. For SFTP, enter a username first. A password is required to browse. NFS skips the prompt.

Browsing SMB shares uses a separate login, even when Finder is connected. If browsing fails, click **Re-enter Password**. After switching accounts, select the folders again.

Click **Choose** to bring the password you entered back to the connection form. NeoMount stores it on your Mac only when you save the connection. Click **Cancel** to leave the form unchanged.

#### What you can browse

| Protocol | Browsing and mounting |
| --- | --- |
| SMB | Leave the path blank or parse <code>smb://nas.local</code>, then click **Browse** to list visible shares. You can select folders across shares. Leave the username blank to choose guest access. Select or enter a share before saving. The server root cannot be mounted. |
| WebDAV | Browsing starts at <code>/</code> by default. If your service has a dedicated endpoint, enter its path first, such as <code>/dav</code>. HTTPS and custom ports are supported. |
| FTP | Start at the root the server exposes. If the server supports anonymous access, leave the username blank and choose anonymous access at the prompt. FTP traffic is unencrypted. Use SFTP or HTTPS WebDAV for sensitive files. |
| SFTP | Enter a username and password. SSH private keys are currently unsupported. Verify the SSH host fingerprint the first time you browse or connect. If your account cannot list the root, enter a path you can access. |
| NFS | No credentials are required. Choose from the exports advertised by the server. You cannot browse inside them. If the server blocks listing or an export is missing, enter its path manually. |

Browsing requires permission to list folders. If you already know a path, enter it directly. Saving a blank path uses <code>/</code> for WebDAV, FTP and SFTP.

### Preferences

<p align="center"><img src="assets/preferences-en.jpg" width="900" alt="Appearance and startup mounting settings inside the main window"></p>

Use **Preferences → Connection settings** to export or import a JSON file. Exports include server addresses, usernames, paths and per-connection startup settings. Passwords and trusted SSH host keys stay on your Mac.

Before importing, review the connections to add, rename or skip. If the address, account and startup setting match, NeoMount applies the name from the file and keeps the existing password and mount. It skips entries that use the same address with a different account or startup setting. On a new Mac, enter the passwords needed for newly imported connections.

<details>
<summary>Dark appearance with a collapsed sidebar (Chinese interface)</summary>
<br>
<img src="assets/main-dark.jpg" width="900" alt="Main window with the compact sidebar in dark appearance">
</details>

<sub>Screenshots show NeoMount 1.10.10 with sample connections. The current Add Connection form also has a Browse button next to Path.</sub>

### Install

1. [Download the DMG](https://github.com/RoperYoung/NeoMount-for-Mac/releases/download/v1.10.13/NeoMount-1.10.13-arm64.dmg), open it, and drag **NeoMount** into **Applications**.
2. Open NeoMount from Applications and add a server.
3. To mount drives when you sign in, enable **Launch NeoMount at login** and **Automatically mount connected services at launch** in Preferences. Enable **Connect when NeoMount starts** for each drive you want to mount.

If an earlier version reports an error connecting to the installer, quit NeoMount, use the DMG above to replace NeoMount in Applications, and reopen it. Your saved connections are retained.

**To update the direct-download edition**, click the NeoMount icon in the Mac menu bar, choose **… → Check for Updates…**, and follow the prompts to install and relaunch. If the install button does nothing after starting an update from Preferences in 1.10.7, close Preferences and click the install button again.

**Upgrading from 1.10.2 or earlier** requires a one-time DMG installation. Turn off launch at login in the old version, quit it and replace NeoMount in Applications. Your connections and common preferences are retained. If NeoMount cannot read an old password from Keychain, enter it again. Re-enable launch at login if needed. You can use in-app updates from then on.

This release requires **macOS 13 or later on Apple Silicon**. An Intel build is not available. Choose System, Simplified Chinese or English in **Preferences → Appearance → Language**, then reopen the app to apply the change.

### Free to use · Privacy and security

NeoMount is free to use, with no subscription, ads or app account. This repository hosts downloads, updates and support material. GitHub’s automatic **Source code** archives contain only the public documentation and assets. Choose the **DMG** to install the app.

- Both the app and DMG are **Developer ID signed**, individually **notarized by Apple**, and have stapled notarization tickets. Releases include SHA-256 checksums.
- NeoMount has no analytics or advertising trackers. Connection settings stay on your Mac. NeoMount encrypts saved passwords locally with AES-GCM and uses credentials only with the servers you choose when browsing, testing or connecting.
- Update checks contact GitHub. Downloads use HTTPS and Sparkle verifies their Ed25519 signatures. Automatic checks can be disabled in Preferences.
- HTTPS certificate verification stays enabled. A changed SFTP host key stops the connection.

See [Security & Privacy](SECURITY.md) for details. Notarization is not a guarantee against every security issue or an endorsement by Apple.

### Before you connect

**Test Connection** checks each WebDAV folder in turn and reports the first path that fails. For other protocols it checks only whether the server port is reachable. You still need to connect to confirm that the drive mounts and check write permissions.

NeoMount accesses files on demand over the network. It offers no offline sync. FTP and SFTP use a bundled rclone bridge for everyday file access and copying. Check compatibility before using software that requires random writes.

For help, [open an issue](https://github.com/RoperYoung/NeoMount-for-Mac/issues) with your macOS version, NeoMount version, protocol and error message. Please leave out passwords, full private server addresses and configuration files.

---

Built with [Sparkle](https://sparkle-project.org/) and [rclone](https://rclone.org/). See [third-party licenses](licenses) and [NeoMount usage terms](LICENSE.txt).
