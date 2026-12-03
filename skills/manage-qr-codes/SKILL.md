---
name: manage-qr-codes
description: List, create, design, organize, track, archive, and delete QR Tiger QR codes for the signed-in account. Use when the user wants to manage QR campaigns, folders, designs, Smart URL (murl) rules, or scan analytics.
---

# Manage QR codes

Work only on the signed-in QR Tiger account. Use `get_dashboard` or `verify_connection` for the account-wide QR total (`totalQrs`). `list_campaigns` `query.total` is a filtered count and excludes bulk.

Before any edit, design change, archive, restore, folder change, member change, ownership change, Smart URL rule change, scan reset, or delete, ask the user to confirm, then call the tool with `confirmed=true`.

Pass a small `limit` on list calls, including `list_campaigns` and `list_folders`, so the result stays under Claude's size limit. If a result is still too large, narrow it with `page`, `limit`, or a single `qrId`.

URL destination changes: always call `update_dynamic_url` (`qrId`, `destinationUrl`, `confirmed=true`). Never `edit_campaign` with `payload.qrUrl` for a URL QR.

Do not call `list_campaigns_api`, `edit_campaign_api`, or `delete_campaign_api`. Use the tools below.

## Find and inspect

- `list_campaigns` lists campaigns. Pass a small `limit`. Other filters: `page`, `search`, `category`, `sort` (1 created, 2 name, 3 scans, 4 updated), `subUserId`. Set `archive=true` to list archived QR codes.
- `get_qr_image` returns the image and details for a `qrId`. For Smart URL (`qrType=murl`), inspect `murlData` here before changing a rule with `update_murl_rule`.
- `download_qr` downloads one QR. Optional `format` is png, svg, pdf, or eps. Optional `resolution` defaults to 256. Pass `type=gs1` for a GS1 image.
- `download_qr_list_csv` exports the campaign list. Optional `archive` and `category`.
- `get_qr_action_history` returns edit history for a `qrId`.
- `get_watchlist` and `get_top_qr_codes` show watched and top-performing QR codes. `update_watchlist` adds or removes one QR after confirmation.

## Create

Prefer type-specific create tools. Static creates need `text`.

- `create_dynamic_qr` — pass `url` (http/https). Optional `payload` for design fields. Prefer this over `create_campaign` for simple URL QRs.
- `create_vcard_qr` — pass structured fields (`name` or `firstName`+`lastName`, plus optional `email`, `company`, `phone`, `address`, `smedia`, etc.). Do **not** JSON-stringify — the server builds `qrUrl`. Optional `payload` merges design fields. Prefer this over `create_campaign` for vCards.
- `create_file_qr`, `create_social_media_qr`, `create_menu_qr`, `create_html_qr` — pass API body in `payload`
- `create_google_form_qr`, `create_app_stores_qr`, `create_mp3_qr`
- `create_facebook_qr`, `create_youtube_qr`, `create_instagram_qr`, `create_pinterest_qr`
- `create_campaign` for any other dynamic campaign, including Smart URL / multi-URL (`qrType=murl`) with `qrCategory` of `location`, `scan`, `language`, `timezone`, or `geo`

Static-only types. Do not create these with `create_campaign`:

- `create_event_qr` with iCalendar or VEVENT text
- `create_sms_qr` with `smsto:` text
- `create_location_qr` with `geo:` text (static geo pin only — not dynamic multi-URL location)
- `create_wifi_qr` with `WIFI:S:...` text
- `create_email_qr` with a `mailto:` link
- `create_text_qr` with plain text
- `create_static_qr` when the category is not one of the tools above. Optional `qrFormat` is png, svg, or pdf.

Smart URL category picker (do not confuse these):

- `qrCategory=location` — country/region routing only (country codes like `US`, `SG`). Not for GPS.
- `qrCategory=geo` — Geo-Fencing / Geo Smart URL when the user gives latitude, longitude, radius, GPS, or says “Geo”.
- Never use `qrCategory=location` for lat/lng/radius. Never use static `create_location_qr` for Geo Smart URL.

For dynamic multi-URL **country** routing, use `create_campaign` with `qrType=murl` and `qrCategory=location` — not `create_location_qr`.

Geo-Fencing / Geo Smart URL (`create_campaign` with `qrType=murl`, `qrCategory=geo` **only**):

- `qrUrl` is the default/fallback destination
- `murlData` must include exactly one `{ "default": true, "URL": "..." }` (usually the same as `qrUrl`)
- Each fence rule needs `location: { type: "Point", coordinates: [longitude, latitude] }` (GeoJSON order: lng first), `radius` (>0; use the km number the user gives, e.g. 10 km → `radius: 10`), and `URL`
- Example payload:

```json
{
  "qrType": "murl",
  "qrCategory": "geo",
  "qrUrl": "https://www.google.com",
  "murlData": [
    { "default": true, "URL": "https://www.google.com" },
    {
      "location": {
        "type": "Point",
        "coordinates": [106.78657, 10.88817]
      },
      "radius": 10,
      "URL": "https://www.instagram.com"
    }
  ]
}
```

`clone_campaign` copies an existing campaign by `qrId`.

## Edit and design

Use type-specific update tools first (ask user, then `confirmed=true`):

- `update_dynamic_url` — **required** to change a simple URL QR destination (`qrId`, `destinationUrl`). Never use `edit_campaign` / `payload.qrUrl` for this.
- `update_vcard` — **required** for structured vCard contact updates; server builds `qrUrl` (do **not** stringify). Never use `edit_campaign` for normal vCard field updates.
- `update_murl_rule` — Smart URL (`murl`) **rules only**. Confirm first, then `confirmed=true`. Use it to:
  1. Change one rule destination `URL`
  2. Rename a location rule country (`matchCountry`=old, `country`=new, `URL`=current or new)
  - Works for `location`, `scan`, `language`, `timezone`, and `geo`
  - Keys: `country` or `matchCountry`+`country` (location), `scan`, `lang`, `timezone` (+ optional `startTime`/`endTime`), `lat`/`lng`/`radius` (geo)
  - Example URL change: `country=US`, `URL=https://...`
  - Example country rename: `matchCountry=SG`, `country=LK`, `URL=http://www.facebook.com`
  - Do **not** use it for campaign rename, design, expiry, archive, adding/deleting rules, or changing scan/lang/timezone keys themselves — those use `edit_campaign` or other tools
  - Call `get_qr_image` first when you need to inspect existing `murlData`

Use `edit_campaign` only for advanced/raw payloads (`qrId` + `payload`):

- Confirm first, then `confirmed=true`
- Campaign-level fields: name, expiry, lock, description, design
- Do **not** use it to change a simple URL QR destination — use `update_dynamic_url`
- Do **not** use it for normal vCard field updates — use `update_vcard`
- Do **not** use it to change one Smart URL rule destination URL or rename a location rule country — use `update_murl_rule`
- Smart URL advanced edits (add/remove rules, change scan/lang/timezone keys): include `qrType=murl`, `qrCategory`, and `murlData` with rule ids from `get_qr_image` — do not invent backend-only fields
- vCard via this tool only when advanced: `payload.qrUrl` must be a **JSON string**

Also:

- `design_qr` previews a design and can save `qrConfig`. Pass the design body in `payload`.
- `update_qr_design` changes the saved design of an existing `qrId`.
- `update_campaign_members` changes who is assigned to a `qrId`.
- vCard slugs are Enterprise only. `check_vcard_slug` checks availability. `set_vcard_custom_slug` sets one. `delete_vcard_custom_slug` removes one from a `qrId`.

## Folders

- `list_folders` and `get_folder` (by `folderId`) show folders and the QR codes inside one folder. Pass a small `limit` on `list_folders`.
- `create_folder` takes the folder body in `payload` (name, members).
- `update_folder` changes name or members.
- `delete_folder` removes the folder and leaves the QR codes in the account.
- `move_qr_to_folder` moves QR codes into a `folderId`.
- `remove_qr_from_folder` takes `qrId` and `folderId`.

## Archive, restore, and delete

An active QR cannot be permanently deleted.

1. Ask the user, then call `archive_campaign` with `confirmed=true`. For several QR codes, use `archive_campaigns_multi` with `qrIds`.
2. Ask again if they want a permanent delete.
3. Only after that confirmation, call `delete_campaign` or `delete_archived_campaigns_multi` with `confirmed=true`. The QR must already be archived. Permanent delete cannot be undone.

`restore_campaign` and `restore_campaigns_multi` put archived QR codes back. Use `list_campaigns` with `archive=true` and a small `limit` to see archived QR codes first.

## Scan analytics

Pass `qrId` unless noted.

- `get_qr_stats` overview, `get_unique_scans` unique scans
- `get_device_stats`, `get_location_stats`, `get_top_locations`
- `get_stats_table`, `get_stats_graph`, `get_time_graph_data`
- `get_gps_graph_data`, `get_gps_scan_map_data`
- `get_murl_stats` with `murlId`, `get_bulk_stats` with `bulkId`
- `get_vcard_contacts_from_qr` for contacts collected by a vCard QR
- `export_qr_data` needs `qrType` and `qrId`
- `reset_qr_data` clears scan data after confirmation. Use it only when the user explicitly wants the scan history removed.

## Ownership

- `get_change_owner_requests` lists pending transfers.
- `request_change_owner` starts a transfer. Pass the request body in `payload`.
- `process_change_owner_request` accepts or rejects a request after confirmation.
