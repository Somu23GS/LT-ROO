# Smart Maintenance Hub — Feature Access Quick Guide

**Build:** `2026-12-05-v1.EM-48`

## 1. Open the Admin controls
1. Sign in with an **Administrator** account.
2. Open **Admin Panel** from the side navigation.
3. Click the **Feature Access** tab.

## 2. Control one employee
1. Select the employee from the **Employee** dropdown.
2. Find the module you want to change.
3. Click its button:
   - **ON** = employee can use the module.
   - **OFF** = employee cannot use the module.
4. Changes save automatically. No separate Save button is required.

## 3. Control all modules for one employee
- **Enable All** — turns on all 14 modules and all 18 Dashboard features for the selected employee.
- **Disable All** — turns off all 14 modules and all 18 Dashboard features for the selected employee.
- **My Profile remains available** as a safe fallback.

## 4. Available modules
- Dashboard
- Breakdowns
- Daily Maintenance Log
- Calendar
- Important Tasks
- Abnormals
- FLUKE Heaters
- Modifications
- Suggestions
- AI Assistant
- Work Plan
- Notifications
- Material Search
- Reports

## 4. Control individual Dashboard features/cards
After selecting an employee, use the **Dashboard Features** section:
- KPI Cards
- Line-wise Breakdown Time
- Daily Logs Card
- Downtime Trend
- MTTR & BD Frequency
- Breakdowns by Line
- Assembly Health
- Important Tasks Card
- Tomorrow Work Plan Card
- Notifications Card
- Recent Breakdown History
- Abnormals by Person
- Suggestions Card
- PM Schedule Card
- Heater Readings Card
- Premium Reward Card
- Coins & Ranking Card
- Live Ticker

Click a card's button to turn it **ON** or **OFF** for that employee. The card disappears when OFF and stays hidden after reload/re-render. If **Dashboard** is OFF, all 18 child controls are disabled until Dashboard is turned ON. Parent restrictions still apply: for example, Breakdowns OFF also hides its related Dashboard cards even if the individual card switch is ON. Admin always sees every card.

## 5. Admin Dashboard preview
- After selecting an employee in **Feature Access**, open **Dashboard** as Admin.
- A banner shows **Dashboard preview: [employee name]**.
- Dashboard cards now follow that employee's saved ON/OFF settings, including related parent-module restrictions.
- Use **Change employee** in the banner to return to Feature Access and choose another employee.
- The selected employee is remembered on that device, including after reload.
- Admin's own navigation and module access remain unrestricted; only the Dashboard card preview changes.

## 6. What happens when a module is OFF
- It disappears from that employee's navigation.
- Direct links to that page redirect to the first allowed module.
- Related Dashboard cards, ticker items and search results are hidden.
- Notifications and AI buttons respect their access settings.
- Other employees are not affected.

## 7. Important rules
- Only **Admin** can change Feature Access settings.
- Administrators always keep full access.
- New employees start with the existing role/department defaults.
- An explicit Admin ON/OFF choice overrides the default for that employee.
- Admin can grant Suggestions, Reports or FLUKE to a selected employee.
- Settings are stored in the existing Google **Config** collection under `feature_access_v1`.
- No new Google Sheet or columns are required.
- Connected devices refresh the setting automatically; a reload also applies it immediately.

## 8. PWA update
Upload **all files from the Build 48 ZIP together** to the same hosting folder. Do not upload only `index.html`, because the service worker cache and version files must update together.

## 9. Build 48 audit result
- Automated browser regression suites passed.
- Live-format reproduction passed for all 16 employees; no Dashboard preview is blank when Ticker, PM or FLUKE cards are OFF.
- Admin mobile and desktop browser audits passed.
- Engineer mobile browser audit passed.
- Feature Access grant/revoke, all 18 Dashboard-card controls, persistence after reload, renderer guards, parent restrictions, Admin selected-employee preview, employee switching, direct-link blocking and Disable All fallback passed.
- Profile photo, Premium, ranking, search, forms, Material Search and reports passed.
- No browser page/console errors, stray code text or horizontal overflow were found.
- JavaScript syntax and ESLint checks passed.
- ZIP integrity and all 10 package files verified.
