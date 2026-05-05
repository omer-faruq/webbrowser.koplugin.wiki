⚠️ **DEPRECATED - NOT RECOMMENDED FOR NEW USERS**

Google has [discontinued the "entire web" search feature](https://support.google.com/programmable-search/answer/12397162) for new Programmable Search Engines. Existing users can continue using their search engines until **January 2027**, but new users cannot create engines that search the entire web.

**For new users**: Please use **Brave Search API** (recommended) or **DuckDuckGo** instead.

----

This guide explains how to create your own **Google Custom Search API** key and **CX ID**, then enable it in the KOReader plugin.  
All steps are designed for the **free quota** (100 queries per day).

---

## ✅ 1. Create a Google Cloud Project

1. Go to: https://console.cloud.google.com/
2. Sign in with your Google account.
3. Click the **project selector** at the top.
4. Choose **New Project** → give it a name → click **Create**.
5. Make sure the new project is **selected** before continuing.

---

## ✅ 2. Enable the Custom Search JSON API

1. In the left menu, go to **APIs & Services → Library**.
2. Search for **"Custom Search API"** or **"Custom Search JSON"**.
3. Click it, then press **Enable**.

This allows your project to use Google’s search endpoints.

---

## ✅ 3. Create an API Key

1. Go to **APIs & Services → Credentials**.
2. Click **Create Credentials → API Key**.
3. Copy the generated key — you'll need it soon.
4. (Optional but recommended) Click **Edit API Key** and:
   - Under **API restrictions**, select **Custom Search API** only.
   - Save changes.

This prevents accidental use of other billable services.

---

## ✅ 4. Prevent Billing Charges

Even if you don’t add a payment method, review these tips:

- Do **not** enable additional paid APIs.
- Stay below the **100 queries/day** free limit.
- Optional: Create a budget alert (0 USD) under  
  **Billing → Budgets & Alerts** if you link a card later.
- Remove the project from the billing account if you have already provided a payment method
  - Billing > Choose your billing account > Manage billing account > find the project's line > actions > Disable Billing option 

You don’t need to activate billing to use the free quota.

---

## ✅ 5. Create a Programmable Search Engine (CX)

1. Visit: https://programmablesearchengine.google.com/
2. Click **Add** or **Create a search engine**.
3. Under **Sites to search**, enter a placeholder (e.g. `example.com`).
4. Click **Create**.

Then:

5. Open your new search engine settings.
6. Go to **Setup** tab.
7. Under **Sites to search**, find **Search the entire web** → enable it.
8. Go to the **Details** or **Basics** tab and copy your **Search engine ID (CX)**.

---

## ✅ 6. Add API Key and CX to Plugin Config

Open your `webbrowser_configuration.lua` and edit the `google_api` section:

```lua
google_api = {
    name = "google_api",
    display_name = "Google API",
    base_url = "https://customsearch.googleapis.com/customsearch/v1",
    api_key = "YOUR_API_KEY_HERE",
    cx = "YOUR_CX_HERE",
    language = "en",
    max_results = 10,
    page_size = 10,
}
```

Replace:
- `YOUR_API_KEY_HERE` with the key from Step 3  
- `YOUR_CX_HERE` with the ID from Step 5

---

## ✅ 7. Enable Google API in the Plugin

In the same file, set:

```lua
engine = "google_api"
```

This makes the plugin use Google search by default.

---

## ✅ 8. Test in KOReader

1. Start KOReader.
2. Open the **Web Browser** plugin.
3. Enter any search query.
4. If everything is correct, results will appear normally.

If you get errors:
- Double-check the `api_key` and `cx`.
- Make sure the Custom Search API is **Enabled**.
- Confirm you are under the free quota.

---

## ✅ 9. Free-Tier Limits

- **Daily limit**: 100 search queries per API key
- **No cost** if you stay within the limit
- Each user needs their **own key** and CX ID

---

You're done!  
You can now perform Google-powered searches directly inside the plugin without getting billed, as long as they remain within the free daily quota.
