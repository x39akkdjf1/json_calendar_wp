# JSON Calendar WordPress Plugin

A lightweight WordPress plugin that fetches calendar events from a JSON endpoint and displays them with the `[json_calendar]` shortcode.

## Short feature list

- Fetches events from a remote JSON endpoint.
- Supports flat arrays, `entries` arrays, `events` arrays, and reference-keyed event objects.
- Displays upcoming events in a responsive three-column image-card grid linked to synced event posts.
- Provides a single featured view for the next upcoming event.
- Supports per-event image positions from an optional companion JSON endpoint without changing the event feed.
- Provides an archive view containing past events as linked image cards.
- Syncs events into a dedicated `json_calendar_event` custom post type.
- Stores event data in real post meta for Elementor Dynamic Tags and ACF.
- Supports configurable result limits.
- Caches remote JSON responses for 15 minutes.
- Includes an admin settings page for the endpoint, next-event headline, and manual sync.
- Escapes and sanitizes output for safer WordPress rendering.
- Requires WordPress 5.8+ and PHP 7.4+.

## Installation

1. Copy the plugin into `wp-content/plugins/json-calendar-wp/`.
2. Activate **JSON Calendar** under **Plugins → Installed Plugins**.
3. Open **Settings → JSON Calendar**.
4. Enter the URL of the JSON endpoint.
5. Add a shortcode to a page or post.

## Configuration

Open **Settings → JSON Calendar** and configure:

### JSON endpoint URL

The endpoint must return valid JSON. The plugin accepts these common formats:

#### Flat event array

```json
[
  {
    "title": "Example event",
    "date": "2030-05-12",
    "image": "https://example.com/event-image.jpg"
  }
]
```

#### `entries` or `events` wrapper

```json
{
  "entries": [
    {
      "title": "Example event",
      "date": "2030-05-12"
    }
  ]
}
```

#### Reference-keyed object

```json
{
  "WID001": {
    "title": "Example event",
    "date": "2030-05-12",
    "image": "https://example.com/event-image.jpg"
  }
}
```

### Next-event headline

The **Next-event headline** setting controls the first line in the featured next-event view. It defaults to:

```text
Next up
```

### Image positions JSON URL

The optional **Image positions JSON URL** setting points to a companion file, such as `https://example.com/kalender/199-image-positions.json`. It must be a JSON object keyed by the event `reference`, with `x` and `y` values from 0 to 100:

```json
{
  "WID000": { "x": 58, "y": 32 }
}
```

The values are used as CSS `object-position` percentages for the cropped `[json_calendar next="true"]` image. References missing from this file remain centered. The event JSON is not modified; leave the setting blank to disable custom positions.

### Manual sync

Use **Settings → JSON Calendar → Sync now** to immediately fetch the endpoint and create or update the synced event posts. The settings page also shows the last sync time and processed-event count.

## Shortcode usage

### Standard calendar view

```text
[json_calendar]
```

The standard view displays upcoming events as image-only cards in a responsive three-column grid. Each image links to the synced event post permalink and keeps its original aspect ratio without height cropping. On hover/focus, the image fades back and shows the event title above centered white `Mehr` text. If an event has no image or no mapped synced-post permalink, the plugin falls back to the existing text-based event output.

Optional limit:

```text
[json_calendar limit="6"]
```

### Next upcoming event

```text
[json_calendar next="true"]
```

This displays only the nearest upcoming event as a large featured image. The featured layout:

- Crops the image with `object-fit: cover`.
- Uses a responsive feature area up to approximately 1700 × 700 px on desktop.
- Uses an approximately 360 × 700 px portrait feature area on mobile.
- Places the configurable headline at the right side of the image.
- Displays the event title as the second line.
- Keeps the image at full opacity.
- Displays the headline, title, and links in black with tight white highlights behind the text instead of one large background panel.
- Shows the event post link and an `alle events` link to the Kulturpage together.
- Does not flip on mouseover or click.
- Omits dates, times, and descriptions from the featured view.

Equivalent mode syntax:

```text
[json_calendar mode="next"]
```

### Past-event archive

```text
[json_calendar archive="true"]
```

The archive displays events that have already happened as image-only cards in the same responsive grid. Each image links to the synced event post permalink, keeps its original aspect ratio without height cropping, and shows the same title-plus-`Mehr` hover/focus treatment. Events without an image or a mapped synced-post permalink fall back to the existing text-based event output. Archive events are ordered with the most recently finished event first.

Optional limit:

```text
[json_calendar archive="true" limit="12"]
```

Equivalent mode syntax:

```text
[json_calendar mode="archive"]
```

### Custom endpoint per shortcode

A shortcode can override the configured endpoint:

```text
[json_calendar url="https://example.com/calendar.json"]
[json_calendar url="https://example.com/calendar.json" next="true"]
[json_calendar url="https://example.com/calendar.json" archive="true"]
```

## Supported event fields

| Field | Purpose |
| --- | --- |
| `title` | Event title. `name` and `summary` are also accepted. |
| `date` | Event start date. |
| `start_date` | Alternative start-date field. |
| `date_end` | Event end date. |
| `end_date` | Alternative end-date field. |
| `time_start` | Start time. |
| `time_end` | End time. |
| `start` | Alternative start date/time field. |
| `datetime` | Alternative date/time field. |
| `end` | Alternative end date/time field. |
| `description` | Event description. `details` and `content` are also accepted. |
| `image` | Event image URL. |
| `reference` | Event reference identifier. |

## Synced event posts and custom fields

Each synced event is stored as a real `json_calendar_event` post using the plugin's default `json-calendar-event` rewrite slug. The final permalink follows your site's permalink structure.

The plugin writes these underscore-prefixed hidden post-meta keys on every sync:

- `_json_calendar_reference`
- `_json_calendar_image_url`
- `_json_calendar_date`
- `_json_calendar_date_end`
- `_json_calendar_time_start`
- `_json_calendar_time_end`
- `_json_calendar_description`
- `_json_calendar_source_url`
- `_json_calendar_image_id` (only when an image has been sideloaded successfully)

The synced event date/time metadata and description are also mirrored into `post_content`, so block themes can display them through the standard Post Content block after a sync. When available, the synced single-post content renders date and time on one metadata line using the `Date:` / `Time:` wording and keeps visible spacing before the following description without altering the original description HTML. Dates are formatted with the site's WordPress date format, while `time_start` and `time_end` are mirrored as escaped feed values without additional reformatting. The image is sideloaded as the featured image when possible. The underscore prefix keeps these fields hidden from the classic Custom Fields metabox, but Elementor Theme Builder Dynamic Tags → Custom Field and ACF can still read them directly by meta key from the synced posts.

## Date behavior

- The standard view shows upcoming events.
- The next-event view selects the nearest upcoming event.
- The archive view shows events whose end date has passed.
- If no end date exists, the event start date is used to determine whether it is in the past.
- Events are sorted chronologically in standard and next-event views.
- Archive events are sorted newest first.

## Caching

Remote event and image-position JSON responses are cached with WordPress transients for 15 minutes. This reduces repeated requests to the external endpoints while keeping the calendar reasonably current.

The cache is separated by endpoint URL and cache version.

## Empty and error states

- Administrators see a configuration message when no valid endpoint is configured.
- Visitors do not see configuration details when the endpoint is missing.
- A temporary-unavailability message is shown when the endpoint cannot be reached.
- An invalid-JSON message is shown when the endpoint does not return valid JSON.
- A dedicated empty message is shown when there are no upcoming or past events.

## Requirements

- WordPress 5.8 or newer
- PHP 7.4 or newer
- A reachable JSON endpoint returning calendar data

## License

GPL-2.0-or-later
