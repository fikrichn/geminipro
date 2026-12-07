# Google AI Pro Free Trial Stacking

## What it does

Scans every Google AI Pro free trial still available on the account, sorts them by duration (shortest first, longest last), puts them all into one Play checkout, and activates them together.

**Due today: US$0.00**

**The 15-month Pro trial tier is removed automatically** - that tier makes the checkout fail to launch, and leaving it in would fail the whole order.

---

## First run: environment check

Double-click **`00_Environment_Check_and_Fix.bat`**

It checks and fixes:

```text
1. Python version (3.9+ required)
2. Whether frida is installed (installs frida==16.5.9 if missing)
3. Where adb is (downloads platform-tools if it cannot be found)
4. The emulator device and the Google account signed in on it
5. Root access
6. Whether Play Store / Google One / Google Play services are installed
7. Whether the module_910.apk billing module exists
```

Continue only after you see **`[OK] Environment check passed`**.

**If it says no Google account was detected**, the environment has a problem. Check the following:

```text
1) Whether a Google account is signed in on the emulator (Settings -> Accounts)
2) Whether Google Play services / Play Store are installed and open normally
3) Whether the emulator can reach the internet (open www.google.com in its browser)
4) If it has just booted, the account list may not have loaded yet; wait 30 seconds and run it again
```

---

## Activate: double-click the main program

Double-click **`Activate_Pro_Trial_Stacking.bat`**

The script automatically:

```text
1. Runs the environment check
2. Finds the emulator and its Google account (no serial number to type)
3. Scans 18 candidate SKUs
4. Selects the free trials, removes the 15-month tier, and sorts by duration
5. Launches one checkout containing all of them
```

**Then do this manually:**

```text
1. Verify that the checkout says US$0.00 is due today
2. Tap [Subscribe]
3. Wait for the final confirmation page (each duration plus its cancel-by date)
4. Tap [Subscribe] again
5. Wait for processing to finish - do not disconnect during those 15 seconds
```

To see which trials are available without opening checkout, double-click `Scan_Only_No_Checkout.bat`.

---

## Tested result (2026-12-04, US account)

```text
g1.play.2tb.ai.student   expires 2027-12-04   12 months
g1.2tb.ai.6months_eft    expires 2027-06-04    6 months
g1.2tb.ai.4months_eft    expires 2027-04-04    4 months
g1.play.2tb.ai           expires 2027-03-04    3 months
g1.2tb.ai.2months_eft    expires 2027-02-04    2 months
------------------------------------------------------------
Due today                 US$0.00
Current Google One plan   Google AI Pro (5 TB)
Storage allowance         5 TB (was 15 GB)
```

---

## How it works

Play's `BillingFlowParams.setProductDetailsParamsList()` accepts **multiple** ProductDetailsParams.

Passing several free-trial SKUs at once makes Play accept all of them, with a total price of $0.00 and multiple trials active at the same time.

```python
items = [
    {"product": "g1.2tb.ai.2months_eft",  "offerToken": T1, "keep": False},
    {"product": "g1.play.2tb.ai",         "offerToken": T2, "keep": False},
    {"product": "g1.2tb.ai.4months_eft",  "offerToken": T3, "keep": False},
    {"product": "g1.2tb.ai.6months_eft",  "offerToken": T4, "keep": False},
    {"product": "g1.play.2tb.ai.student", "offerToken": T5, "keep": False},
]
bridge.launch({"action": "launch", "items": items, ...})
```

### Correct condition for selecting trials

A trial offer has **two phases** (the free period and the paid period after it), not one:

```python
phases = row.get("phases")
if phases and int(phases[0].get("micros") or -1) == 0:
    # phases[0] is the free period; phases[1] is the $19.99 period
    picked.append(...)
```

Writing `len(phases) == 1` would select none of them.

---

## Pitfalls

| Symptom | Cause | What to do |
|---|---|---|
| No Google account detected | Emulator is not signed in / Play services are missing / no network | Follow the troubleshooting steps above |
| Checkout says "and N more" | Normal; only three items are expanded | Ignore it; everything is selected |
| Another Subscribe prompt after tapping Subscribe | That is the final confirmation page | Tap it again |
| "Processing" changes to "No internet connection" | **Disconnecting during checkout voids the order** | Start over and keep the connection stable for those 15 seconds |
| "Something went wrong on our end" | Leftover dialog from a previous failure | Press Back to close it, then retry |
| Subscription page shows a cancel-by date | It is calculated from the **shortest** trial | Normal |
| Google One home still shows 15 GB total | App cache | Force-stop it, clear StorageDetailsCache, then reopen it |

---

## Managing the trials afterward

Each trial **renews independently** and has a different expiry date. Example:

```text
2027-02-04  g1.2tb.ai.2months_eft     ->  starts charging $19.99/month
2027-03-04  g1.play.2tb.ai            ->  starts charging $19.99/month
2027-04-04  g1.2tb.ai.4months_eft     ->  starts charging $19.99/month
2027-06-04  g1.2tb.ai.6months_eft     ->  starts charging $19.99/month
2027-12-04  g1.play.2tb.ai.student    ->  starts charging $19.99/month
```

To avoid being charged, cancel each trial separately before it expires under `Play -> Payments and subscriptions -> Subscriptions`.

**Cancelling a subscription does not remove its benefits immediately**; each one remains usable until its own expiry date.

---

## Requirements

```text
Windows + Python 3.9+
Android emulator (MuMu / LDPlayer / BlueStacks), rooted
Google account signed in on the emulator
Play Store + Google One installed on the emulator
Stable access to Google (especially during the 15-second checkout)
The account must have no active Google One subscription
```

---

## Directory layout

```text
geminipro\
  00_Environment_Check_and_Fix.bat   Run this first
  Activate_Pro_Trial_Stacking.bat    Main program
  Scan_Only_No_Checkout.bat          Show available trials only
  One_Click_Environment_Setup.bat    Environment setup only (entry point for setup_env.py)
  pro_trials.py                      Core logic + environment check
  setup_env.py                       Automatic adb / frida setup
  README.md
  _plan_a_lib\                       Frida billing bridge library (do not modify)
    multiline_ultra.py
    plan_a_device.py
    plan_a_envcheck.py
    modules\module_910.apk           Billing 9.1.0; required
```

---

## Verified trial SKU list

```text
g1.2tb.ai.18months_eft      18 months
g1.2tb.ai.12months_eft      12 months
g1.2tb.ai.9months_eft        9 months
g1.2tb.ai.6months_eft        6 months
g1.2tb.ai.4months_eft        4 months
g1.2tb.ai.3months_eft        3 months
g1.2tb.ai.2months_eft        2 months
g1.2tb.ai.1month_eft         1 month
g1.2tb.ai.subs_variant      12 months
g1.play.2tb.ai               3 months
g1.play.2tb.ai.student      12 months
g1.5tb.ai.12months_eft      12 months
g1.5tb.ai.6months_eft        6 months
g1.30tb.ai.12months_eft     12 months
```

**Removed: the 15-month tier** (`g1.2tb.ai.15months_eft`) - that tier makes the checkout fail to launch.

Each account can receive a different combination. Trials that have already been used will not be found, and the script skips them automatically.
