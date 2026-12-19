# Week 8 lab: the Contoso Service app, business rules, saving your work and the product catalogue

Both labs run in the **Contoso** environment. This is the **last weekend before the trials end** (31 December), so the backup on Saturday is not optional.

Copilot and sales accelerator features in trials change often. If a setting isn't where these steps say, look for the closest match in **App settings**, and skip anything your trial doesn't offer.

---

## Saturday 19 December: the app, US 17, the backup and the catalogue (about 1 hour 45 minutes)

### Part 1 — CUS-29: the Contoso Service app (30 minutes)

**The story:** As a service coordinator, I want one Contoso Service app that shows only Accounts, Contacts, Appliances, Service Contracts, Cases and our dashboard, so that I'm not lost in Sales Hub's menus.

| AC | Given / When / Then |
| --- | --- |
| AC1 | Given Power Apps → Apps, when I look at the list, then I see an app called Contoso Service. |
| AC2 | Given I open Contoso Service, when I look at the left menu, then I see only Insights, Customers and Service, and nothing such as Leads, Opportunities or Quotes. |
| AC3 | Given I open Contoso Service, when it loads, then Contoso Service Overview is the first page I see. |
| AC4 | Given I'm on an account, when I select + New Appliance on its Appliances subgrid, then the quick create form opens with the account filled in. |
| AC5 | Given an Ordered appliance in Contoso Service, when I open it, then I see Mark as installed. |

**Build the app**

1. **Solutions → Contoso Configuration → New → App → Model-driven app**. Name: `Contoso Service` → **Create**.
2. **Add page → Dashboard** → tick **Contoso Service Overview** → **Add**. Add it first, so the app opens on it.
3. **Add page → Dataverse table** → tick Account, Contact, Appliance, Service Contract, Case and **Show in navigation** → **Add**.
4. Shape the menu: rename *Group1* to `Insights`, add the groups `Customers` and `Service`, then drag each page into its group:

   | Group | Pages |
   | --- | --- |
   | Insights | Contoso Service Overview |
   | Customers | Accounts, Contacts |
   | Service | Appliances, Service Contracts, Cases |

5. **Save → Publish → Play.**

**Rebuild the Mark as installed button.** Modern commands belong to one app, so the Sales Hub button doesn't appear here.

1. In the app designer: **Appliances** page → **⋯ → Edit command bar → Main form → Edit**. Choose **Power Fx** if asked.
2. **+ New → Command**. Label `Mark as installed`, a tick icon, **Action: Run formula**:

   ```
   Patch(Appliances, Self.Selected.Item, {'Appliance status': 'Appliance status (Appliances)'.Installed});
   Notify("Appliance marked as installed", NotificationType.Information, 30000)
   ```

3. **Visibility: Show on condition from formula**, then on **Visible**:

   ```
   Self.Selected.Item.'Appliance status' = 'Appliance status (Appliances)'.Ordered
   ```

4. **Save and Publish.** If the button gives "There are no component libraries associated with this app", wait 2–3 minutes for the library to finish publishing, then press **Ctrl + F5**.

Test AC1–AC5 in the app, then move CUS-29 to Done.

### Part 2 — US 17: a reason is required to decommission (25 minutes)

| AC | Given / When / Then |
| --- | --- |
| AC1 | Given Appliance status is Ordered or Installed, when I open the appliance, then Decommission reason is hidden. |
| AC2 | When I set Appliance status to Decommissioned, then Decommission reason appears and is required. |
| AC3 | Given Decommission reason is empty, when I save a decommissioned appliance, then I'm stopped until I fill it in. |

1. Check **Decommission reason** is on the Appliance main form. A business rule can't show a field that isn't on the form.
2. **Appliance → Business rules → + New business rule.** Name: `Require decommission reason`.
3. **Condition:** Appliance status · Equals · Decommissioned.
4. **True (✓):** Show/Hide Field → Decommission reason → Show; Set Business Required → Business Required.
5. **False (✗):** Show/Hide Field → Hide; Set Business Required → Not Business Required. Without this branch the field stays visible and required after you change the status back.
6. **Scope:** Entity → **Validate → Save → Activate.**

**The import trap.** Show/Hide and Set Business Required only act on forms. An Excel import or a flow can still save a decommissioned appliance with no reason. To block those too, add **Show Error Message** on the true branch when Decommission reason has no data: Show Error Message runs on the server with Entity scope.

### Part 3 — Save your work before the trials end (15 minutes, everyone)

1. **Solutions → Contoso Configuration → Publish all customisations → Export solution.** Version `1.0.0.2`, **Unmanaged**. Download it. Export again as **Managed** and keep both.
2. Export your data. For each, open the view, **Export to Excel**, and save the file:

   | Table | View |
   | --- | --- |
   | Accounts | All Accounts |
   | Contacts | All Contacts |
   | Appliances | All active appliance |
   | Service Contracts | Active Service Contracts |
   | Cases | Active Cases |

3. Do the same for **Northwind**: your Northwind solution (unmanaged and managed) and its clinics, health packages and bookings.
4. Save everything in one folder named `D365 bootcamp backup` on your own computer or OneDrive.

### Part 4 — The product catalogue (30 minutes)

**Sales Hub → change area (bottom left) → App Settings → Product Catalog.** Microsoft's order is discount list, unit group, products, price list, then publish.

1. **Discount Lists → New:** `Builder`, type *Percentage* → **Save** → **Related → Discounts → New Discount**:

   | Begin quantity | End quantity | Percentage |
   | --- | --- | --- |
   | 20 | 49 | 5 |
   | 50 | 9999 | 8 |

2. **Unit Groups → New:** `Plan`, primary unit `Plan` → **Save**.
3. **Families and products → Add Family:** `Service plans` → **Save**. On the family, **Product Properties → New:** `Visits per year`, *Whole number*.
4. Select **Service plans** → **Add Product** for each (unit group Plan, default unit Plan, decimals 0):

   | Name | Product ID | Visits per year |
   | --- | --- | --- |
   | Bronze plan | PLAN-B | 1 |
   | Silver plan | PLAN-S | 2 |
   | Gold plan | PLAN-G | 4 |

5. **Price Lists → New:** `Builders 2027`, currency GBP, start date today → **Save** → **Price List Items → New** for each, unit Plan, *Currency amount*, discount list **Builder**: Bronze £90, Silver £120, Gold £180.
6. On each product, set **Default price list** = Builders 2027.
7. Open **Service plans → Publish → Publish Hierarchy**. A product in a family can only be published once the family is active.
8. **Check it:** open any open opportunity, set **Price list** = Builders 2027, add **Silver plan × 40**. The line should be 40 × £120 = £4,800, less 5% = **£4,560**.

### Saturday checks

- [ ] Contoso Service opens on the dashboard, with only Insights, Customers and Service in the menu, and Mark as installed works there.
- [ ] Decommissioned needs a reason; Installed hides the field again.
- [ ] **You have Contoso Configuration 1.0.0.2 (unmanaged and managed), your Northwind solution, and Excel exports saved outside the trial.**
- [ ] Three plans published in the Service plans family; 40 Silver plans price at £4,560.

---

## Sunday 20 December: forecasting, sales accelerator, Copilot and the export (about 70 minutes)

### Step 1 — Forecast (15 minutes)

1. **App settings → Forecast configuration → + New** → template **Org chart forecast**.
2. Name: `Contoso Q1 2027`. Hierarchy top user: Alex Morgan. Period: Quarterly, starting Q1 2027.
3. Activate it, then open **Forecasts** and view it. Edit Sam's Campus Lets Leeds opportunity to close in February 2027 with £3,000 and check it rolls up. If you don't have that opportunity (the Week 7 leads weren't built in class), create it first: account Campus Lets Leeds, owner Sam Patel.
4. **Goal (if time):** **App settings → Goals → + New:** `Sam Q1 2027 revenue`, metric Revenue, goal owner Sam Patel, manager Alex Morgan, 1 January to 31 March 2027, target £20,000 → **Save → Recalculate**.

### Step 2 — Sales accelerator (15 minutes)

1. **App settings → Sales accelerator** (or **Get started with sales accelerator**) → turn it on for your security roles.
2. Create a **sequence**: `New lead follow-up` with 3 steps: Email (day 0), Phone call (day 2), Task “Send brochure” (day 5).
3. Connect it to a lead and open the **Work list** to see the next step.
4. If **Assignment rules** are available: create one that assigns leads from Liverpool to Sam Patel.

### Step 3 — Copilot in Sales (30 minutes)

1. **App settings → Copilot** (or **Copilot in Sales** settings) → turn Copilot on for Sales Hub.
2. Open the **Harbour View Homes** account → Copilot pane → **Summarise this account**.
3. Open the Campus Lets Leeds opportunity → ask Copilot **What’s new with this opportunity?**
4. Draft an email with Copilot: *Follow up on the appliance cover proposal and suggest a call next week.* Review and edit it before you would send it.
5. Ask Copilot to **prepare me for my meeting** with Campus Lets Leeds.

Discuss: what should a human always check in Copilot's output before it goes to a customer?

### Step 4 — Update your backup (10 minutes, everyone)

You exported on Saturday. Today's forecast, goal and sequence are new, so export again:

1. **Solutions → Contoso Configuration → Publish all customisations → Export solution**. Version `1.0.0.3`, **Unmanaged**, then **Managed**. You'll import the unmanaged one in January so you can keep building.
2. Export **Products** (All Products) and **Opportunities** to Excel, or screenshot the catalogue.
3. Add the files to your `D365 bootcamp backup` folder, next to Saturday's.

### Sunday checks

- [ ] A forecast shows Q1 2027.
- [ ] A 3-step sequence exists and appears on a lead's work list.
- [ ] Copilot summarised an account and drafted an email.
- [ ] **Your backup folder has Contoso Configuration 1.0.0.3 (unmanaged and managed), your Northwind solution, and Excel exports.**

---

## Over the break

Work on your [holiday project](../northwind/holiday-project.md): your own small CRM, designed 21–24 December, built 27–30 December in your current trial and exported on 30 December.


On **9 January** you start new trials and import these files (Week 9 lab, Step 0). Without the export, you'd rebuild Weeks 4–8 by hand.
