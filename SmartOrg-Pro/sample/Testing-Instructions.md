# Smart Org Pro — Certification Testing Instructions

## 1. Source code repository

Repository:
https://github.com/vistadatamining-rgb/Smart-Org-Pro

The repository is intended to be publicly accessible. No username or password should be required. The certification reviewer should be able to open the repository and inspect the source code directly.

## 2. Sample report

Open `sample/SmartOrgPro-Certification-Sample.pbix` in Power BI Desktop.

The sample report is intended to demonstrate the Smart Org Pro visual with sample organizational data and supporting report visuals. The report includes an in-report hints and tips section with field mapping and interaction guidance.

> Before publishing the PBIX to a public repository, verify that it contains only synthetic/demo data and a dedicated, revocable certification license. Do not publish customer data or a production/customer license key.

## 3. Required data roles

1. Map **Employee ID** and **Manager ID**. Both are required.
2. Employee ID should be unique for each person.
3. Manager ID should refer to an Employee ID in the dataset. Rows with an empty Manager ID appear at the top as root nodes.
4. Optionally map fields such as Name, Title, Department, Photo URL, and Performance % to enrich employee cards.
5. Add measures to **Data card values** to display KPI data cards. **Data card targets** and **Data card previous period** are optional.
6. Add additional measures to **KPI measures** for the hover panel.

## 4. Interaction tests

Use the sample report to verify the following interactions:

- Select an employee card and check cross-filtering of other report visuals.
- Use Ctrl+click to select multiple employee cards.
- Click an empty area of the chart to clear the selection.
- Right-click an employee card and inspect the native Power BI context menu.
- Use the plus/minus controls to expand or collapse hierarchy branches.
- Use Ctrl+mouse wheel or the on-visual zoom controls to zoom.
- Hover over a card to inspect KPI details, where configured and enabled by the license.

## 5. Formatting and configuration tests

Open the visual's Format pane and review the available settings, including:

- Card style and layout
- Theme and connector styling
- Conditional formatting and performance indicators
- Performance bar configuration
- Focus mode and automatic collapse settings
- Department colors and department legend
- KPI performance
- Zoom and pan
- License and About sections

Availability of certain formatting and interaction features depends on the active license tier.

## 6. License test

For Premium feature verification, use only a dedicated certification license issued for this purpose. Enter the key in **Format pane > License** and follow the activation fields shown by the visual.

Do not include a production/customer key in a public sample file or public repository. If a certification key is embedded in the PBIX, it must be intentionally designated for public test use, time-limited, and revocable.

## 7. Privacy

The publisher's privacy information is available at:
https://vistacompany.ir/smart-org-pro-Privacy/

Product support:
https://vistacompany.ir/smart-org-pro/

Publisher contact:
vista.datamining@gmail.com
