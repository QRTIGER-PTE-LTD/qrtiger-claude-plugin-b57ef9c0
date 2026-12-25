# QR Tiger for Claude

QR Tiger lets Claude list, create, edit, organize, and report on QR codes in a signed-in Professional or Enterprise QR Tiger account. A free plan is refused at consent and cannot use the connector.

## Use it

Connect the QR Tiger connector in Claude and sign in. Then ask Claude to list your QR codes, create a URL or vCard QR, update a destination, organize folders, or show scan stats. Archive, edit, and delete wait for confirmation in the chat before any change is made.

## Data

The plugin stores nothing itself. After you sign in, account data is sent only to the signed-in QR Tiger account through https://api.qrtiger.com/mcp.

## What the tools can send, publish, delete, pay or change access to

Most tools only read: dashboard totals, campaign lists, QR images, folders, scan stats, watchlist, and vCard contacts collected by a QR.

These tools act in the signed-in account, and only after the chat confirmation the skill requires:

- **Publish.** Create tools (`create_dynamic_qr`, `create_campaign`, `create_vcard_qr`, `create_html_qr`, `create_menu_qr`, `create_file_qr`, and the other `create_*` tools) save a QR in the account. Anyone who scans that QR can open its destination or landing page. `update_dynamic_url`, `update_vcard`, `update_murl_rule`, `edit_campaign`, and `update_qr_design` change what an existing QR shows or where it sends scanners. `set_vcard_custom_slug` publishes a public vCard URL.
- **Delete.** `archive_campaign` and `archive_campaigns_multi` hide QR codes. `delete_campaign`, `delete_campaigns_multi`, and `delete_archived_campaigns_multi` permanently delete archived QR codes. `delete_folder` removes a folder and leaves the QR codes in the account. `delete_vcard_custom_slug` removes a custom vCard URL. `reset_qr_data` clears scan history for one QR.
- **Change access.** `update_campaign_members` changes who on the team can use a QR. `create_folder` and `update_folder` can set folder members. `request_change_owner` asks another QR Tiger account to take ownership. `process_change_owner_request` accepts or rejects that transfer and moves the QR codes.
- **Send.** `request_change_owner` sends the transfer request to the other account identified by email. The plugin does not send marketing email or SMS.
- **Pay.** No tool charges a card, buys a plan, or changes billing.

Privacy policy: https://www.qrcode-tiger.com/privacy-policy
