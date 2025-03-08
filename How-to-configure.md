# Configuring the Shopify StoreHoursManager App

This guide provides step-by-step instructions on how to configure the **StoreHoursManager** app for your Shopify store.

## Installing and Configuring the App

Once the **StoreHoursManager** app is installed, follow these steps to set up your store hours:

1. Navigate to your **Shopify Admin Panel**.
2. Click on **Apps** and select **StoreHoursManager**.
3. Choose the specific hours during which your store should be open.
4. Optionally, you can set the store to remain closed for the entire day.

![chrome-capture-2025-3-8 (2)](https://github.com/user-attachments/assets/1e11f706-0acf-4b82-8295-89fd296f2994)


---

## Adding the Button Controller to Your Theme

To integrate the button controller into your Shopify theme, follow these steps:

1. In your **Shopify Admin Panel**, navigate to **Online Store → Themes**.
2. On the next page, select the **Product Page** from the top menu.
3. In the **Template Editor**, go to **Product Information**.
4. Add the **StoreHoursManager button controller** as shown in the image below.

![Shopify Theme Button Controller Setup](https://github.com/user-attachments/assets/370e2858-734c-41e2-8ee7-6889110ca585)

After completing these steps, your store will be properly configured with the **StoreHoursManager** app, ensuring accurate and automated store hour management.

---

## Configuring the .env File

To fully configure the **StoreHoursManager** app, you must update your `.env` file with the necessary credentials. Below is an example `.env` file:

```
SHOPIFY_API_KEY=5819f87c8a2d4b1df4f992f6c9c944a9
SHOPIFY_STOREHOURS_ID=b22bed6e-bdf1-4669-a170-ee6ba8b6f34e
SHOPIFY_THEME_EXTENSION_ID=b22bed6e-bdf1-4669-a170-ee6ba8b6f34e
SHOPIFY_STOREFRONT_UI_ID=b22bed6e-bdf1-4669-a170-ee6ba8b6f34e
SHOPIFY_ALERT_ID=b22bed6e-bdf1-4669-a170-ee6ba8b6f34e

SHOPIFY_STORE_CLOSED_ID=2141b5a6-8116-475d-abf5-b8aba9cdaa1c
SHOPIFY_STORE_HOURS_BLOCK_CHECKOUT_ID=4891d797-dd91-4705-8615-7cf2560ada34
SHOPIFY_CART_CHECKOUT_VALIDATION_ID=4891d797-dd91-4705-8615-7cf2560ada34

SHOPIFY_CHECKOUT_UI_ID=6c693d9d-a591-4b98-9bd3-05518c168e12

SHOPIFY_API_SECRET=8f2b748c29f452494fab0a1d8833ce0f
SHOPIFY_ACCESS_TOKEN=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
SHOPIFY_SHOP=daniel-neto-test.myshopify.com
```

### Obtaining the `SHOPIFY_API_SECRET`

To get the `SHOPIFY_API_SECRET`, follow these steps:

1. Visit [[Shopify Admin](https://admin.shopify.com/)](https://admin.shopify.com/).
2. Navigate to **Apps and Sales Channels**.
3. Click on **Develop Apps** (button at the top).
4. Select the app you are configuring.
5. Copy the **API Access Token** from the app settings.

![chrome-capture-2025-3-8 (1)](https://github.com/user-attachments/assets/21bd714f-8eac-4b4a-9c9c-27818a1d1ea5)

---

## Enabling Checkout Rules

To enable checkout rules for the **StoreHoursManager** app, follow these steps:

1. Go to [[Shopify Admin](https://admin.shopify.com/)](https://admin.shopify.com/).
2. Navigate to **Settings**.
3. Select **Checkout Rules**.
4. Click on **Add Rule**.
5. Scroll down, add the rule, and turn it on.

![chrome-capture-2025-3-8](https://github.com/user-attachments/assets/32ae1c38-6690-4433-8547-d6aab1e0e98f)


After completing these configurations, your Shopify store will be fully set up with the **StoreHoursManager** app, ensuring automated store hour management and checkout validation based on store hours.