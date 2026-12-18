---
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Selligent Custom Journey Trigger

{% hint style="info" %}
This destination is currently under final review and will be available soon.
{% endhint %}

[Selligent](https://doc.commandersact.com/features/destinations/destinations-catalog/selligent) is an omnichannel marketing automation platform.\
This destination reports segment membership changes to Selligent by triggering a custom journey entry point. When a user enters a segment, Selligent receives a call with <mark style="color:blue;">`statut`</mark>  = <mark style="color:blue;">`1`</mark> . When the user leaves it, Selligent receives a call with <mark style="color:blue;">`statut`</mark>  = <mark style="color:blue;">`0`</mark> . Each call carries the user's Selligent master identifier (<mark style="color:blue;">`individu_maitre_id`</mark> ) and the segment name, so Selligent can keep one up-to-date membership record per user and segment, and use it to start or stop journeys.

## Key features

The Selligent Custom Journey Trigger destination provides the following key features:

* **Segment membership sync**: segment entries and exits are sent to Selligent as they happen. No file export or manual import is needed.
* **Active / not active status**: each user and segment pair is sent with a status (<mark style="color:blue;">`1`</mark>  on entry, <mark style="color:blue;">`0`</mark>  on exit). Selligent keeps the latest status rather than a history of calls.
* **Order preserved within a batch**: if the same user enters and leaves the same segment within one batch, the two calls are sent in their original order, so the final status in Selligent is the right one.
* **Date normalization**: the optional creation date accepts ISO 8601 dates and Unix timestamps, and is converted to the format Selligent expects.
* **Reliable outcome reporting**: an event is only reported as <mark style="color:blue;">`success`</mark>  when Selligent confirms the record was inserted or updated, not just when the API call was received.

## Destination setup

{% hint style="info" %}
Select the segments to share in the **Audience** tab. To send only users who granted a given consent category, use the **Filters** tab (see [Destination filters](https://doc.commandersact.com/features/destinations/destination-filters)).
{% endhint %}

#### Prerequisites on the Selligent side

The custom journey and its entry point must already exist in Selligent before you activate this destination. The entry point must accept the following parameters:

| Parameter            | Type on Selligent side                  | Content                                                       |
| -------------------- | --------------------------------------- | ------------------------------------------------------------- |
| `individu_maitre_id` | Integer (SQL `INT`)                     | Master individual identifier of the user                      |
| `segment_name`       | Text, 20 characters max (`VARCHAR(20)`) | Name of the Commanders Act segment                            |
| `statut`             | Status                                  | `1` (active, segment entry) or `0` (not active, segment exit) |
| `vendor_creation_dt` | Date and time (`DATETIME`)              | Optional creation date                                        |

Your Selligent contact provides the client ID, the client secret, the organization API URL, and the journey and entry point names.

#### Segment names

Each record in Selligent is identified by the user's <mark style="color:blue;">`individu_maitre_id`</mark>  **and** the segment name. The segment name is sent as it is in Commanders Act, with leading and trailing spaces removed.

{% hint style="warning" %}
**Segment names are limited to 20 characters.** A segment whose name is longer is **not truncated**: every entry and exit for that segment is rejected with <mark style="color:blue;">`segment_name_too_long`</mark> . Truncating would risk merging two different segments into the same Selligent records. Rename the segment before activating it on this destination.
{% endhint %}

{% hint style="warning" %}
The link between a segment and its records in Selligent relies only on the name:

* **Renaming a segment** starts new records under the new name. Records written under the previous name are no longer updated and keep their last status.
* **Two segments with the same name** update the same records in Selligent.
{% endhint %}

#### Configuration

<table><thead><tr><th width="342">Setting</th><th>Description</th></tr></thead><tbody><tr><td><code>Client Id</code></td><td><em><strong><code>Required</code></strong></em><br>Client identifier provided by Selligent.</td></tr><tr><td><code>Client Secret</code></td><td><em><strong><code>Required</code></strong></em><br>Client secret provided by Selligent, usually through a separate channel. It is sent with the client ID to authenticate each call and never appears in logs.</td></tr><tr><td><code>Organization API URL</code></td><td><em><strong><code>Required</code></strong></em><br>Base URL of your Selligent organization API, for example <code>https://&#x3C;instance>.slgnt.eu/Portal/Api/organizations/&#x3C;ORGANIZATION>/</code>. Must start with <code>https://</code>. A trailing slash is optional.</td></tr><tr><td><code>Custom Journey Name</code></td><td><em><strong><code>Required</code></strong></em><br>Name of the custom journey in Selligent. Default: <code>COMMANDERS_ACT_INBOUND</code>. Letters, digits, <code>_</code> and <code>-</code> only.</td></tr><tr><td><code>Entry Point Name</code></td><td><em><strong><code>Required</code></strong></em><br>Name of the entry point within that journey. Default: <code>commanders_act_input</code>. Letters, digits, <code>_</code> and <code>-</code> only.</td></tr></tbody></table>

If a setting is missing or invalid, no event is sent and the whole batch fails with one of the following details: <mark style="color:blue;">`missing_credentials`</mark> , <mark style="color:blue;">`invalid_organization_url`</mark> , <mark style="color:blue;">`invalid_journey_or_entrypoint`</mark> .

### Field mappings

{% hint style="info" %}
Properties can be remapped using our [Smart Mapping](https://doc.commandersact.com/features/destinations/advanced-mapping#smart-mapping) feature.\
To stop sending the optional <mark style="color:blue;">`Vendor Creation Date`</mark> , clear its mapping.
{% endhint %}

<table><thead><tr><th width="204">Smart Mapping Fields</th><th width="202">Commanders Act Default Properties</th><th width="200">Sent to Selligent as</th><th>Rules</th></tr></thead><tbody><tr><td><code>Individu Maitre Id</code></td><td><code>user.id</code></td><td><code>individu_maitre_id</code></td><td><em><strong><code>Required</code></strong></em>. Digits only, maximum <code>2147483647</code>. A missing value is rejected with <code>missing_individu_maitre_id</code>; a value with letters, signs, decimals or above the maximum is rejected with <code>invalid_individu_maitre_id</code>.</td></tr><tr><td><code>Vendor Creation Date</code></td><td><em>None</em></td><td><code>vendor_creation_dt</code></td><td>Optional. See accepted formats below. A value that cannot be converted is <strong>not sent</strong>, and the event is still processed.</td></tr></tbody></table>

{% hint style="warning" %}
<mark style="color:blue;">`Individu Maitre Id`</mark> must be the **Selligent** master identifier, not a Commanders Act or website identifier. If `user.id` does not hold that value in your data, remap the field to the property that does. Otherwise, events are either rejected (non-numeric IDs) or, worse, written to the wrong Selligent individuals (numeric IDs from another system).
{% endhint %}

The following values are set automatically:

| Property Name  | Property Value                                               |
| -------------- | ------------------------------------------------------------ |
| `segment_name` | `context.segment_name`, trimmed (20 characters max)          |
| `statut`       | `1` for `user_enters_segment`, `0` for `user_leaves_segment` |
| `user_id`      | `0` (fixed value)                                            |

#### Vendor Creation Date formats

| Value in your data                  | Sent to Selligent         | Note                                                  |
| ----------------------------------- | ------------------------- | ----------------------------------------------------- |
| `2026-12-16T14:35:42.123`           | `2026-12-16T14:35:42.123` | Sent as is                                            |
| `2026-12-16T14:35:42.123456Z`       | `2026-12-16T14:35:42.123` | Kept to 3 decimals, `Z` removed (value is UTC)        |
| `2026-12-16`                        | `2026-12-16T00:00:00.000` | Time set to midnight                                  |
| `1766068542` (Unix seconds)         | `2025-12-18T14:35:42.000` | Converted to UTC                                      |
| `1766068542123` (Unix milliseconds) | `2025-12-18T14:35:42.123` | Converted to UTC                                      |
| `2026-12-16T14:35:42+01:00`         | _Not sent_                | Offsets other than `Z` are not supported              |
| `2026-12-16T14:35`, `16/12/2026`    | _Not sent_                | Seconds are required; other formats are not supported |

{% hint style="info" %}
ISO dates **without** a time zone are sent without any conversion. Timestamps and dates ending in <mark style="color:blue;">`Z`</mark>  are sent in UTC. If your dates mix both, the values stored in Selligent will not share the same time reference.
{% endhint %}

#### Request example

For a user entering the segment `VIP`:

```json
{
  "user_id": 0,
  "parameter_values": {
    "individu_maitre_id": "123456",
    "segment_name": "VIP",
    "statut": "1",
    "vendor_creation_dt": "2026-12-16T14:35:42.123"
  }
}
```

### Reading delivery statuses in Event Delivery

Selligent can answer a call as received while still refusing it functionally: the actual outcome is in the response message. An event is reported as `success` only when Selligent confirms the record was inserted or updated. Any other answer is reported as <mark style="color:blue;">`rejected`</mark> , with Selligent's message as the detail.

| Status     | Detail                       | Meaning                                                                                                                                                                     |
| ---------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `success`  | `record_inserted`            | Selligent created a new record for this user and segment.                                                                                                                   |
| `success`  | `record_updated`             | A record already existed for this user and segment, and its status was updated. This is the normal outcome for a segment exit or a re-entry.                                |
| `filtered` | `unsupported_event`          | The event is neither a segment entry nor a segment exit. Nothing was sent.                                                                                                  |
| `rejected` | `missing_segment_name`       | The event has no segment name.                                                                                                                                              |
| `rejected` | `segment_name_too_long`      | The segment name exceeds 20 characters. See Segment names.                                                                                                                  |
| `rejected` | `missing_individu_maitre_id` | No value for `Individu Maitre Id`.                                                                                                                                          |
| `rejected` | `invalid_individu_maitre_id` | The value is not a whole number within the allowed range.                                                                                                                   |
| `rejected` | `unauthorized`               | Selligent refused the credentials. Check the client ID and client secret.                                                                                                   |
| `rejected` | _Selligent message_          | Selligent received the call but did not write the record (for example an unknown journey or entry point, or an unexpected parameter). The detail shows Selligent's message. |
| `rejected` | `http_<code>`                | Selligent returned an HTTP error without a readable message.                                                                                                                |

{% hint style="info" %}
When Selligent does not answer within 5 seconds, or returns a temporary error (rate limiting or server error), the call is retried once immediately, then handled by the platform's [automatic retries](https://doc.commandersact.com/features/destinations#sources-vs-destinations). Replaying a call is safe: it updates the same record with the same status.
{% endhint %}

{% hint style="info" %}
A <mark style="color:blue;">`success`</mark>  status means Selligent stored the membership status. Whether a journey then sends a message to the user depends on how the journey is configured in Selligent, and is not visible in Commanders Act.
{% endhint %}
