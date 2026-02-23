Welcome to the GrocerEye-Privacy-Policy wiki!

# Privacy Policy — GrocerEye

**Effective Date:** February 23, 2026
**Last Updated:** February 23, 2026

---

## 1. Introduction

GrocerEye ("we", "our", or "us") is a grocery price-tracking and shopping-list application for Android. This Privacy Policy explains what information we collect, how we use it, and the choices you have regarding your data. By downloading or using GrocerEye, you agree to the practices described in this policy.

If you have any questions or concerns, please contact us at the address provided in Section 11.

---

## 2. Information We Collect

We collect only the information necessary to provide and improve the GrocerEye service. The table below summarises each category of data.

| Category | Examples | Purpose | Stored |
|---|---|---|---|
| **User-generated content** | Shopping list items, price reports, budget entries, staple preferences | Core app functionality | Locally on device (AsyncStorage) |
| **Camera data** | Photos taken via receipt scanner and fridge scanner | AI-powered price extraction and item recognition | Processed transiently; not retained after analysis |
| **Purchase & subscription data** | Subscription tier, billing period, transaction ID | Unlock premium features; validate entitlements via RevenueCat | Locally on device and RevenueCat servers |
| **Notification preferences** | Whether Saturday staples reminder is enabled | Schedule local push notifications | Locally on device |
| **Device & usage data** | App version, platform (Android), crash logs | Diagnose bugs and improve stability | Not collected unless you opt in to crash reporting |

GrocerEye does **not** collect your name, email address, phone number, precise location, contacts, or any government-issued identification.

---

## 3. How We Use Your Information

**Shopping list and price data** are stored exclusively on your device. We do not transmit this data to our servers or any third party unless you explicitly use the Share feature, in which case you control what is shared and with whom via your device's native share sheet.

**Camera images** captured by the receipt scanner and fridge scanner are sent to our AI processing service solely to extract price and item information. Images are processed in real time and are not stored, indexed, or used for any purpose other than returning results to you within the same session.

**Subscription and purchase data** are handled by RevenueCat, Inc. on our behalf. RevenueCat receives your Google Play transaction identifiers and entitlement status to validate your subscription. RevenueCat's privacy practices are described at [https://www.revenuecat.com/privacy](https://www.revenuecat.com/privacy).

**Push notifications** are scheduled locally on your device using Expo Notifications. We do not use remote push notification infrastructure or transmit device tokens to our servers.

---

## 4. Permissions We Request

GrocerEye requests the following device permissions. Each permission is requested only when the relevant feature is first used and can be revoked at any time in your Android device settings under **Settings → Apps → GrocerEye → Permissions**. Denying or revoking a permission disables only the specific feature that depends on it; the rest of the app continues to function normally.

| Permission | Android Declaration | Why It Is Needed | Required |
|---|---|---|---|
| **Camera** | `android.permission.CAMERA` | Capture photos of receipts and fridge contents for AI-powered price extraction and item recognition | Optional |
| **Post Notifications** | `android.permission.POST_NOTIFICATIONS` | Display the weekly Saturday staples reminder and price-drop alerts as local push notifications | Optional |
| **Internet** | `android.permission.INTERNET` | Fetch live store price data, process AI receipt/fridge scans over HTTPS, and validate subscriptions via RevenueCat | Required for online features |
| **Billing** | `com.android.vending.BILLING` | Process in-app subscription purchases through Google Play Billing | Required for paid plans |
| **Receive Boot Completed** | `android.permission.RECEIVE_BOOT_COMPLETED` | Re-schedule local notifications (e.g., the Saturday staples reminder) after the device restarts so they are not lost | Optional |
| **Vibrate** | `android.permission.VIBRATE` | Provide haptic feedback when interacting with buttons, toggles, and list items | Optional |

### Camera

The Camera permission is used exclusively by the **Receipt Scanner** and **Fridge Scanner** features, both of which are available on Plus and Family plans. When you open either scanner, the app activates the rear camera to capture a single photo. That image is transmitted over an encrypted HTTPS connection to our AI processing service, which extracts price and item information and returns the results to the app. The image is not stored on our servers, not associated with your identity, and not used for any purpose other than returning the scan result within that session. You are always in control of when the camera is activated — it is never accessed in the background.

If you deny the Camera permission, the receipt and fridge scanner features will be unavailable. All other features, including the shopping list, price reports, budget tracker, and price alerts, remain fully functional.

### Post Notifications

The Post Notifications permission (required on Android 13 and above) allows GrocerEye to display local push notifications on your device. We use this permission for two purposes: (1) a **weekly Saturday evening reminder** that your staple items will be automatically added to your shopping list the following morning, and (2) **price-drop alerts** when a tracked item's price falls below your set target. All notifications are scheduled and delivered locally on your device — we do not use remote push notification servers or transmit your device token to any third party. You can manage individual notification types within the app under Settings, and you can revoke the permission entirely at any time in your device settings.

### Internet

Internet access is required for GrocerEye to fetch live grocery price data from participating stores, to transmit receipt and fridge scan images to our AI processing service over HTTPS, and to communicate with RevenueCat's servers to validate your subscription entitlement. The app does not transmit your shopping list, budget data, or personal preferences over the internet — that data remains on your device.

### Billing

The Billing permission is declared to enable in-app subscription purchases through Google Play Billing. All payment processing is handled entirely by Google Play. GrocerEye does not receive, store, or have access to your payment card details. The only purchase-related data we receive is a transaction identifier, which is shared with RevenueCat solely to confirm your active subscription tier.

### Receive Boot Completed

This permission allows GrocerEye to receive a system broadcast when your device restarts. It is used solely to re-register any scheduled local notifications (such as the Saturday staples reminder) that would otherwise be cleared when the device powers off. No data is collected or transmitted as a result of this permission.

### Vibrate

This permission enables haptic feedback — subtle vibrations — when you tap buttons, toggle items, or complete actions within the app. It is used to improve the tactile feel of the interface and is entirely optional. No data is collected as a result of this permission.

---

## 5. In-App Purchases and Subscriptions

GrocerEye offers a freemium model with the following paid plans:

- **GrocerEye Plus** — $3.99/month or $29.99/year
- **GrocerEye Family** — $6.99/month or $49.99/year

All payments are processed by Google Play. We do not receive or store your payment card details. Subscription management, cancellation, and refunds are handled through your Google Play account. Transaction identifiers are shared with RevenueCat solely to validate your active entitlement.

Subscriptions automatically renew unless cancelled at least 24 hours before the end of the current billing period. You can manage or cancel your subscription at any time via **Google Play → Subscriptions**.

---

## 6. Data Sharing and Third Parties

We do not sell, rent, or trade your personal information. We share data only in the limited circumstances described below.

**RevenueCat, Inc.** receives Google Play transaction identifiers and subscription status to validate in-app purchases. RevenueCat acts as a data processor on our behalf and is contractually prohibited from using this data for any other purpose.

**AI processing service** receives camera images transiently during receipt and fridge scans. Images are not retained after the session ends.

**Legal requirements.** We may disclose information if required to do so by law, court order, or governmental authority, or if we believe in good faith that disclosure is necessary to protect our rights, your safety, or the safety of others.

---

## 7. Data Retention and Deletion

All shopping list data, price reports, budget entries, and preferences are stored locally on your device. You can delete this data at any time by:

- Removing individual items within the app, or
- Uninstalling GrocerEye, which removes all locally stored app data.

Subscription records held by RevenueCat are retained for the period required to comply with financial regulations (typically seven years) and in accordance with RevenueCat's own retention policy.

---

## 8. Children's Privacy

GrocerEye is not directed at children under the age of 13. We do not knowingly collect personal information from children under 13. If you believe a child under 13 has provided us with personal information, please contact us and we will take steps to delete it promptly.

---

## 9. Security

We take reasonable technical and organisational measures to protect the information stored on your device and transmitted to our services. Camera images are transmitted over encrypted HTTPS connections and are not persisted after processing. However, no method of transmission over the internet or electronic storage is 100% secure, and we cannot guarantee absolute security.

---

## 10. Changes to This Policy

We may update this Privacy Policy from time to time. When we do, we will revise the "Last Updated" date at the top of this page. For material changes, we will provide a notice within the app. Your continued use of GrocerEye after any changes constitutes your acceptance of the updated policy.

---

## 11. Contact Us

If you have questions, concerns, or requests regarding this Privacy Policy or your data, please contact us at:

**GrocerEye Support**
Email: GrocerEye4@gmail.com

---

*This Privacy Policy was last updated on 23 February 2026.*


