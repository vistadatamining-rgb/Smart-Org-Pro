# Certification Notes – Smart Org Pro 2.3.1.0

## 1. Microsoft Certification Requirements

| # | Microsoft Item | Implementation / Resolution |
|---|---|---|
| 1 | 100.3.3.3 – URLs | No `youtu.be` short links are included in the source code. The Partner Center video URL should use the full URL: https://www.youtube.com/watch?v=kKX8p5bh4V8 |
| 2 | 100.6.1 – Privacy Policy | The privacy policy is provided in `privacy/index.html`. Its publicly accessible URL must match the `privacyUrl` value in `src/Core/appInfo.ts` and the Privacy Policy URL configured in Partner Center. The same URL is also available in the Format pane under About. |
| 3 | 1180.2.5 – Right-click Context Menu | `selectionManager.showContextMenu` is implemented for data-point cards and empty report canvas space. |
| 4 | 1200.1.1.1 – Code Repository | The complete certification source code is maintained in the public GitHub repository on the `certification` branch. Generated folders such as `node_modules`, `dist`, and `.tmp` are excluded. |
| 5 | 1180.2.2.3 – Filter Out | Selecting an employee card or a department in the legend applies a basic filter through `host.applyJsonFilter`. Ctrl-click supports multiple selections. Clicking empty space or selecting an already-selected item clears the filter. Other report visuals respond to the applied filter. Highlight and dim states are restored from `options.jsonFilters`. |
| 6 | 1180.2.3.1 – Sample File Hints | Sample data and configuration guidance are provided in `docs/SAMPLE-FILE-HINTS.md` and `sample/SmartOrg-Pro-sample-data.csv`. An in-visual guidance message is displayed when no data is bound. |

## 2. Version and API Information

- Product: Smart Org Pro
- Certification version: 2.3.1.0
- Power BI Custom Visual API version: 5.10.0
- Source repository: https://github.com/vistadatamining-rgb/Smart-Org-Pro
- Certification branch: `certification`
- Visual package configuration: `pbiviz.json`

The API version configured in `pbiviz.json` is 5.10.0.

Compatibility with Power BI Desktop, Power BI Service, and Power BI Report Server must be verified against the API versions supported by the respective target environments.

Do not assume that all Power BI Report Server releases support the same API version as the latest Power BI Desktop release.

## 3. Source Code Build Instructions

Requirements:

- Node.js version compatible with the project's `package.json` engines requirement.
- npm
- Power BI Visuals Tools (`pbiviz`)

Build the visual from the `SmartOrg-Pro` source directory:

```bash
npm ci
npx pbiviz package
```

The generated `.pbiviz` package is placed in the `dist` directory.

Use the version configured in `pbiviz.json` and verify that the generated package corresponds to version 2.3.1.0.

## 4. GitHub Repository

Public repository:

https://github.com/vistadatamining-rgb/Smart-Org-Pro

Certification source:

https://github.com/vistadatamining-rgb/Smart-Org-Pro/tree/certification/SmartOrg-Pro

The certification branch already exists. Update it directly rather than creating another branch.

Example commands:

```bash
git checkout certification
git pull origin certification
git add -A
git commit -m "Update Smart Org Pro 2.3.1.0 certification documentation"
git push origin certification
```

The `gitHubUrl` property in `pbiviz.json` should reference the public repository URL.

If this property is changed, rebuild the visual package and verify the resulting package before submission.
