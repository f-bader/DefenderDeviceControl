# Defender Device Control

[Open the policy editor](https://f-bader.github.io/DefenderDeviceControl/) · [Download the standalone HTML file](https://github.com/f-bader/DefenderDeviceControl/raw/refs/heads/main/index.html)

Create, import, edit and check Microsoft Defender for Endpoint Device Control policies in your browser. Select the platform at the top of the editor.

| Platform | Import | Download |
| --- | --- | --- |
| **Windows · XML** | Rules and groups together or separately, including individual `PolicyRule` and `Group` files | `PolicyRules.xml` and `PolicyGroups.xml` |
| **macOS · JSON** | One Device Control v2 policy with settings, groups and rules | `device-control-policy.json` |

The editor keeps a separate draft for each platform. You can switch between drafts without losing edits. Switching platforms does not convert the policy. **Download each draft before you reload or close the page.**

## Get started

1. Select **New policy**, **Samples**, or the import button for your platform.
2. Open **Device groups**. Create a group and select how the device must match its conditions.
3. Open **Policy rules**. Include or exclude groups by name or ID. Add entries to allow, deny or audit access.
4. Open **Troubleshooting**. Select a finding to open the affected rule or group.
5. Review the policy in **View XML** or **View JSON**. You can edit or copy the source here.
6. Download the policy. For Windows, save both XML files from the same session.

Samples use fresh IDs. Replace example identifiers such as `EXAMPLE0001` with values from your devices.

## Windows

- In **Device groups**, you can configure removable media, Windows portable devices, optical drives and printers. Compatibility notes identify platform and printer restrictions.
- The **Add descriptor** dialog includes a PowerShell command for the selected property. Select **Copy** to use it on a Windows computer.
- **Access entries** let you select disk, file or print permissions and audit options. The editor calculates the access mask. You can limit an entry to specific users, groups or computers.
- The **Samples** menu offers a mixed device policy, read-only removable storage and printing with auditing.

### Group IDs and rule scope

Load both XML files before you change a group ID. **Edit group** and **View XML** update references in the loaded rules. If the editor cannot identify a group after several XML changes, change its ID separately. **External** means the editor cannot find that ID in the loaded groups.

You can save a rule without an included group. The editor warns you because the rule can apply broadly. Check exclusions, entry conditions and default enforcement. Microsoft’s [Audit Default Deny example](https://github.com/microsoft/mdatp-devicecontrol/blob/main/windows/printer/Audit%20Default%20Deny.md) uses empty inclusion and exclusion lists.

### Legacy XML

The editor shows a banner when it converts older XML. The original files stay unchanged.

- **Device groups.** The editor converts `<Groups>` to `<PolicyGroups>`. It preserves IDs, descriptors and names. It sets missing types to `Device`. For an unnamed group, it uses the first comment inside the group or a numbered name.
- **Policy rules.** Rules that already use `GroupId` need no conversion. An older rule can have a single descriptor in an inclusion or exclusion list. The editor moves that descriptor into a new group and inserts its ID in the rule. See [Microsoft’s portable device example](https://github.com/microsoft/mdatp-devicecontrol/blob/main/windows/device/Intune%20OMA-URI/Scenario%207%20WPD%20Policy%20Sample%2C%20e.g.%20iPhone.xml).
- **Duplicate entry IDs.** In a converted rule, the first entry keeps its ID. Later entries with the same ID get new IDs.

Mixed lists and lists with multiple descriptors stay intact. Edit them in **View XML**. Review the generated groups and download both files if assignments changed.

## macOS

- Open **Policy settings** to enable protection by device type, select the default action and set the notification link.
- Create groups by device family, vendor ID, product ID, serial number, APFS encryption or SD card properties. A condition can also refer to an earlier group by UUID.
- Select device-specific permissions for removable media, Apple devices, portable devices or Bluetooth devices. Use **Generic** for common access operations.
- Use **Edit group** to update a UUID and its references in rules and group conditions. Use **View JSON** to edit nested queries. The editor can also update references after an unambiguous ID change in JSON.
- Try **Read-only removable media**, **Audit Apple devices** or **Block Bluetooth transfers** under **Samples**.

The JSON file contains the entire policy. Review any unsupported audit options before saving an imported entry. The editor also shows a version requirement for SD card conditions.

## Troubleshooting

**Policy checks** run automatically after imports and edits. The number on the tab shows how many findings need review. The editor checks the active draft for missing references, duplicate IDs, broad rule scope, incompatible conditions and conflicting access entries. On macOS, it also checks group order and device protection settings.

The guide contains ten expandable sections in addition to the automatic checks.

| Section | What to check |
| --- | --- |
| Device Control status | Defender platform and engine versions, default action and last policy update |
| Validate both XML files | File syntax and group dependencies with `MpCmdRun.exe` |
| Effective configuration | Group Policy, registry paths, device families and Intune assignments |
| Log files and Event Viewer | Locations and search terms for `MPDeviceControl`, `MPDlpLog`, `MPLog` and Windows event channels |
| Policy errors and fallback | The last successful policy load and failures to load the previous package |
| Printer access | Print queue, spooler, connection type and Print permission (64) |
| USB and removable media | Device interfaces, identifiers, disk permissions and file permissions |
| Advanced hunting | Four Defender XDR queries for policy events, blocked access, printers and USB devices |
| macOS diagnostics | JSON validation, sensor status, Full Disk Access and active policy settings |
| Collect diagnostics | Defender support archives, MDE Client Analyzer and macOS diagnostics |

Use **Copy** next to a PowerShell command, Terminal command or KQL query. The editor never runs commands. Only **Collect diagnostics** includes commands that create archives. Review archives for sensitive information before sharing them.

## Offline use and privacy

Open the downloaded `index.html` in a modern browser. It contains all scripts, styles, icons, samples and troubleshooting instructions. You do not need a web server or an installation. The editor processes policies in memory and does not upload them. External documentation and Defender XDR require a network connection.

## Before deployment

The editor checks the draft. It cannot confirm which policy Defender loaded. Validate the downloaded files on a test device. Check the active policy and test the intended access before deployment.

| Platform | Microsoft documentation | Microsoft examples |
| --- | --- | --- |
| Windows | [Policy reference](https://learn.microsoft.com/en-us/defender-endpoint/device-control-policies) · [XML validation](https://learn.microsoft.com/en-us/defender-endpoint/device-control-configure#validate-device-control-xml-files-with-mpcmdrun) | [Windows policies](https://github.com/microsoft/mdatp-devicecontrol/tree/main/windows) |
| macOS | [Policy reference](https://learn.microsoft.com/en-us/defender-endpoint/mac-device-control-overview) · [JSON validation](https://learn.microsoft.com/en-us/defender-endpoint/mac-device-control-configure) | [JSON schema and policies](https://github.com/microsoft/mdatp-devicecontrol/tree/main/macOS/policy) |

This is an independent community project.
