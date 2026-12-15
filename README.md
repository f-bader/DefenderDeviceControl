# Defender Device Control

[Open the policy editor](https://f-bader.github.io/DefenderDeviceControl/)

Create and edit Microsoft Defender for Endpoint Device Control policies for Windows. The editor runs in your browser and produces the two XML files used with Group Policy, `PolicyRules.xml` and `PolicyGroups.xml`.

## Get started

1. Choose **New policy**, try a policy under **Samples**, or use **Import XML** to open existing rules and groups together. You can also import individual `PolicyRule` and `Group` files.
2. Under **Device groups**, create a group and choose how its descriptors should match. **Add descriptor** includes a copyable PowerShell command to look up the selected property on Windows.
3. Under **Policy rules**, include or exclude groups by name or GUID. Add entries to allow, deny, or audit access. You can scope entries to users or computers.
4. Review the result in **View XML**. Use **Download XML** to save each file before closing the tab.

The samples generate fresh IDs when the page loads. Save both files from the same session and replace example values such as `EXAMPLE0001` with your own device identifiers.

## Rules without included groups

You can save a rule with no included groups. The editor warns you because the rule may apply broadly. Check exclusions, entry conditions, and default enforcement before deployment. Microsoft’s [Audit Default Deny example](https://github.com/microsoft/mdatp-devicecontrol/blob/main/windows/printer/Audit%20Default%20Deny.md) uses empty inclusion and exclusion lists.

## Legacy XML

Import a legacy `DeviceGroups.xml` with a `<Groups>` root to convert it to `<PolicyGroups>`. The editor preserves group IDs, descriptors, and existing names. It fills in missing types with `Device` and uses the first comment directly inside each unnamed group as its name. Groups without a comment get a numbered name.

Windows rules already using `PolicyRules` and `GroupId` need no conversion. Some older rules, such as [Microsoft’s portable device example](https://github.com/microsoft/mdatp-devicecontrol/blob/main/windows/device/Intune%20OMA-URI/Scenario%207%20WPD%20Policy%20Sample%2C%20e.g.%20iPhone.xml), put a device descriptor directly in an inclusion or exclusion list. The editor moves a single inline descriptor into a new group and inserts its ID in the rule. If entries in that converted rule share an ID, the first keeps it and subsequent duplicates get new IDs. Mixed or multi-descriptor lists stay intact and are editable in **View XML**.

A banner confirms conversion. Review the generated groups and download both XML files if rule assignments changed. The original files stay unchanged.

## Offline use and privacy

[Download index.html](https://github.com/f-bader/DefenderDeviceControl/raw/refs/heads/main/index.html) and open it in a modern browser. All scripts, styles, icons, and examples are included. No installation or web server is required.

The editor processes XML locally in the browser. It does not upload policies, run PowerShell commands, or apply settings to devices. Changes stay in memory until you download the XML.

## Before deployment

Load both files before changing a group ID. **Edit group** and **View XML** update references in the loaded rules automatically. Download both files after an ID change. If the editor cannot match a referenced group after several XML changes, apply the ID change separately. A group marked **External** references an ID missing from the loaded groups.

The editor performs basic checks. Validate both files with [Microsoft Defender’s XML validation commands](https://learn.microsoft.com/en-us/defender-endpoint/device-control-configure#validate-device-control-xml-files-with-mpcmdrun) and test the policy on a pilot device before deployment.

See [Microsoft’s Device Control policy reference](https://learn.microsoft.com/en-us/defender-endpoint/device-control-policies) and [Windows policy examples](https://github.com/microsoft/mdatp-devicecontrol/tree/main/windows) for details.

This is an independent community project.
