# Voxus Campaign

A **server-side Google Tag Manager** variable template for [Voxus](https://www.voxus.com.br)
advertisers. It credits Voxus in GA4 for visits that started after a Voxus ad, without changing
anything in the browser.

When a visitor saw a Voxus ad and later comes to your site directly (typing the address, from a
bookmark), GA4 records the visit as direct traffic. This template adds the Voxus campaign to the
GA4 hit that **opens the session**, inside your server container, before the hit reaches Google.
GA4 then records one session attributed to Voxus, with its conversions. Your GA cookies, client ID
and sessions are left as they are.

## Contents

- [Requirements](#requirements)
- [Install](#install)
- [Set up](#set-up)
- [Check it in preview](#check-it-in-preview)
- [How it decides](#how-it-decides)
- [Data sent to Voxus](#data-sent-to-voxus)
- [Limitations](#limitations)
- [Support](#support)
- [License](#license)

## Requirements

- A **server-side GTM container**, with the **GA4 client** receiving your site's GA4 hits (your
  web container's Google tag sends them to the server container), and a **Google Analytics: GA4
  tag** in the server container that sends them on to GA4. The client alone sends nothing: without
  the tag, GA4 gets no data at all.
- A **Voxus key** for your advertiser account (`vxsgtm_...`). Voxus sends it; ask your Voxus
  contact. It identifies your account and Voxus campaign, so there is nothing else to configure.
- The Voxus tag on your site. The template reads two cookies the tag writes to compare Voxus with
  your other paid media (see [How it decides](#how-it-decides)); without them, Voxus is credited
  whenever the visitor saw a Voxus ad.

## Install

From the Community Template Gallery: in the server container, **Templates → Variable templates →
Search Gallery**, and add **Voxus Campaign**. Installing it from the Gallery is what lets GTM offer
you its updates.

## Set up

1. **Create four variables** from the template (**Variables → User-defined → New → Voxus
   Campaign**):

   | Variable | "What this variable returns" | Other field |
   | --- | --- | --- |
   | `Voxus Campaign - verify` | Voxus campaign | **Voxus key**: the key Voxus sent |
   | `Voxus Campaign - source` | Source | **Voxus campaign variable**: `{{Voxus Campaign - verify}}` |
   | `Voxus Campaign - medium` | Medium | **Voxus campaign variable**: `{{Voxus Campaign - verify}}` |
   | `Voxus Campaign - name` | Name | **Voxus campaign variable**: `{{Voxus Campaign - verify}}` |

   Only `- verify` asks Voxus; the other three read its answer, so the three values always agree.

2. **Add the three values to your GA4 hits with a transformation**: **Transformations → New →
   Augment event**.
   - **Parameters to augment**: `campaign_source` = `{{Voxus Campaign - source}}`,
     `campaign_medium` = `{{Voxus Campaign - medium}}` and `campaign_name` =
     `{{Voxus Campaign - name}}`.
   - **Matching conditions**: leave empty, so it always applies.
   - **Affected tags**: **Some tags**, included tag type **Google Analytics: GA4**.

   A transformation covers every GA4 tag in the container, including ones added later, without
   editing them. Never map `{{Voxus Campaign - verify}}` itself to a parameter.

3. **Check it in preview** (below), then **publish**.

To remove it, delete the transformation and the four variables. Hits are
then sent exactly as before.

## Check it in preview

Open your site in a new session with the server container in preview mode, and select the first
GA4 hit (`page_view`):

- **Tags**: your **Google Analytics: GA4** tag **fired** for the hit. If it didn't, the hit never
  reaches GA4, with or without Voxus: fix the tag's trigger first.
- **Console**: one `Voxus Campaign: applied (campaign_...)` or `Voxus Campaign: not applied
  (<reason>)` line for the hit. The reasons are listed below.
- **Outgoing HTTP requests**: up to **three** calls to `api.voxus.tv/verify/sgtm` for the hit
  (see [Calls to Voxus](#how-it-decides)); none for a visitor answered in the last minute.
- **Event data** sent to Google: `campaign_source`, `campaign_medium` and `campaign_name` from Voxus
  when it says `applied`, and your original values otherwise.
- **No errors** in the console before you publish. A template whose permissions were changed on
  import can fail on every hit.

Mid-session hits always say `not applied (not_session_start)`: only the hit that opens a session
is ever changed.

## How it decides

The template changes **only** the GA4 hit that opens a session (`x-ga-system_properties.ss`), and
only when Voxus was the visitor's last paid media. In every other case the hit is sent unchanged.

First, without any network call, it leaves the hit unchanged when:

| Reason in the console | Rule |
| --- | --- |
| `not_session_start` | The hit doesn't open a session. |
| `campaign_on_event` | The hit already has `campaign_source`, `campaign_medium`, `campaign_name` or `campaign_id`. |
| `no_page_location` | The hit has no `page_location`. |
| `paid_media_on_page_location` | The page URL has a `utm_*` parameter, or a parameter whose name contains `gclid`, `gbraid`, `wbraid`, `fbclid`, `source`, `partner`, `parceiro`, `origem`, `affiliate` or `afiliado` (case-insensitive). A parameter named exactly `source` is site navigation and doesn't count. A click on a Voxus ad (`utm_source=voxusmediamanager`) is already credited by GA4. |
| `other_media_cooldown` | Another paid media was seen in the last 30 minutes (cookie `voxusmediamanager_ot_block_window`, written by the Voxus tag). |
| `no_voxus_key` | The **Voxus key** field is empty. |
| `no_visitor_ip` | The visitor's IP is unknown. It comes from the `CF-Connecting-IP` request header when present, else from the address GTM resolves. Only trust that header if your container is behind Cloudflare. |
| `ipv6_visitor_ip` | The visitor's IP is IPv6. Voxus records ad views by IPv4, so an IPv6 visitor can't be matched. An IPv4-mapped address (`::ffff:a.b.c.d`) counts as IPv4. |

Otherwise it asks Voxus whether this visitor saw an ad:

```
GET https://api.voxus.tv/verify/sgtm?visitor_ip=<visitor IP>&page_url=<page_location>
X-Voxus-Key: <your Voxus key>
X-Voxus-Template-Version: <this template's version>
```

| Answer | Result |
| --- | --- |
| The visitor saw a Voxus ad, and no other paid media is more recent | `applied`: the hit gets the source, medium and campaign Voxus answers. |
| The visitor saw a Voxus ad, but other paid media is more recent | Unchanged (`other_media_more_recent`). |
| The visitor didn't see a Voxus ad | Unchanged (`not_seen`). |
| The key is wrong | Unchanged (`verify_failed: bad_key`). Check the key Voxus sent. |
| The page isn't on your account's domains | Unchanged (`verify_failed: not_whitelisted`). Ask Voxus to add the domain. |
| No answer within 1 second, an error, or an unusable answer | Unchanged (`verify_failed`). |

**Voxus or other paid media.** When the Voxus tag recorded another paid media (cookie `other_v2`)
in the last 24 hours, the most recent one wins: Voxus is credited only if its ad view is more
recent. On a tie, the other media wins. A time ahead of your server's clock (the visitor's
browser clock, or Voxus's, running ahead) counts as just now; one more than 24 hours ahead is
ignored.

**Calls to Voxus.** GTM evaluates the three field variables in parallel, and each one evaluates
`Voxus Campaign - verify`, so the hit that opens a session can make up to three identical calls.
Their answers are the same, so the three values agree. Only if one call fails while another
succeeds can one hit get an original value next to a Voxus one. Each answer is kept in the
server's template storage for a minute per key and visitor IP (a failed call for 30 seconds), so
other sessions the same visitor opens soon after (another tab) make no new call. Expired answers
are removed from the storage, so it only holds the last couple of minutes of visitors.

## Data sent to Voxus

For the hit that opens a session, and only when the rules above pass, the template sends Voxus:

- the **visitor's IP address**;
- the **page URL** (`page_location`), which Voxus checks against your account's domains;
- your **Voxus key**;
- the template's **version**, so Voxus knows which release you run.

Voxus uses the IP to look up whether that visitor saw your Voxus ads, and answers with the campaign
to credit. The template doesn't send cookies, GA client IDs or any other event data. Cover this
transfer in your privacy policy as your data protection rules require.

### Permissions

| Permission | Why |
| --- | --- |
| Reads event data: `x-ga-system_properties`, `page_location`, `campaign_source`, `campaign_medium`, `campaign_name`, `campaign_id` | to know if the hit opens a session, already has a campaign, and which page it is for |
| Reads cookies: `other_v2`, `voxusmediamanager_ot_block_window` | to compare Voxus with your other paid media |
| Reads the request: headers `cf-connecting-ip`, `forwarded`, `x-forwarded-for`, `x-real-ip`, and the remote address | to know the visitor's IP |
| Sends HTTP requests to `https://api.voxus.tv/verify/sgtm*` only | to ask Voxus |
| Accesses template storage | to reuse Voxus's answer for a visitor for a minute |
| Logs to the console, in debug mode only | to show `applied` / `not applied` in preview |

## Limitations

- **IPv6 visitors** can't be matched (see `ipv6_visitor_ip`).
- **The campaign is fixed in the key.** If your Voxus campaign changes, Voxus sends a new key.
- **One campaign per account**: the template credits the default Voxus campaign of your account.

## Support

Maintained by [Voxus](https://www.voxus.com.br). Report problems in
[Issues](https://github.com/Voxus-Midia-Ltda/gtm-template-voxus/issues), or ask your Voxus contact.

## License

[Apache License 2.0](LICENSE).
