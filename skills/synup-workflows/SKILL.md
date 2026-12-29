---
name: synup-workflows
description: Use when the user wants to look something up or get something done in their Synup account through the Synup MCP server, such as finding a client or location, checking listings and directory sync, reading or replying to reviews, planning or scheduling posts, or checking local rankings. Covers how to find the right Synup tool and the rule to show drafts and ask before changing anything.
metadata:
  openclaw:
    homepage: https://synup.com/developers/mcp/
---

# Synup workflows

The `synup` MCP server acts on the user's real Synup workspace. A workspace (an agency) has **clients**, the businesses it manages. Each client has **locations**, and each location has listings on directories, reviews, posts and rankings.

## Reaching the tools

Synup has several hundred actions. Depending on a choice the user made when signing in, the server shows them in one of two ways:

- **Every action listed directly**, with names like `list_clients` and `get_listings_rollup`. Call them by name.
- **Finder tools**, sometimes alongside common actions you can call directly.
  - `search_os_tools`: find actions by what you want to do, for example "reply to a review".
  - `list_os_tools`: browse actions by area.
  - `describe_os_tool` / `describe_os_tools`: read an action's exact inputs.
  - **A runner**, which runs an action by name with its arguments. Use the `runner` returned by search or describe. It will be `read_os_tool`, `write_os_tool` or `destructive_os_tool`. Pass the action name in `name` and its inputs in `arguments`. Use these only if the server lists them. If it lists `call_os_tool` instead, use that.

If an action is listed directly, call it directly instead of going through a runner. The action names below work either way. Read an action's inputs before you first call it. They differ from action to action and can change, so never guess field names.

## Ground rules

- **Never invent ids.** Turn names into ids with `list_clients` and `list_locations`, then reuse those ids. If a name matches more than one client or location, ask which one.
- **Read freely, ask before writing.** Before anything that changes data (replying to a review, creating or editing a post, editing a location, deleting anything), show the user exactly what will be sent and where, then wait for a clear yes. Mention any credit cost or public effect before asking. If the cost is unknown, use a read-only quote when available. Ask even when Synup does not require a separate approval.
- **Report what actually happened.** Say what the response says (saved as a draft, scheduled, published, failed), not what you expected.
- **Respect refusals.** If a call is refused, explain it plainly: the person may not have access to that client, or their plan may not include it. Don't retry with other ids, another tool or another runner to get around it.

## Common jobs

### Find a client or location

- `list_clients`: the workspace's clients, newest first. Pass `search` to find one by name.
- `list_locations`: locations, filtered by `clientId`, `search`, `status` or `tags`.
- `get_location_by_id`: one location's full profile, including address, hours and categories.

### Check listings

- `get_listings_rollup`: health across all of one client's locations, covering sync rate, connection problems, duplicates and which locations need attention.
- `get_location_listing_overview`: one location's status on each directory, how complete its Google profile is, duplicates, and what needs fixing.

Lead with what needs action. Don't list every directory.

### Read and reply to reviews

Pick the tool by the question:

- `get_client_review_stats`: exact counts, unanswered reviews and average rating for one client, all-time or over a date range.
- `get_reviews_rollup`: comparing a client's locations, or its all-time headline numbers.
- `list_client_newest_reviews`: the latest 1–100 reviews across a client’s locations. Set limit to the requested number and stop after one call.
- `list_reviews`: the review text for one location, page by page. Needs that location's real `locationId`. `clientId` is optional; if you send it, it must be the client the location belongs to. Stop when you have the requested number. Only if the user wants every matching review, follow `nextCursor` as `cursor` until it is null. Filter by `sites`, `sentiment`, `status` (`responded` or `unreplied`), `keyword`, `from` and `to`, and use `sort: "lowest"` to bring low ratings first.
- `get_review_analytics`: rating, volume, response rate and themes over time.
- **Totals:** use the stats or rollup tool. Don't call `list_reviews` for each location and add up the results.
- **Location not found or not accessible:** check the id with `list_locations`. If the location the user named is there under a different id, use that id. If it isn't there, say so and stop.
- **Replying:** write the reply in chat and show it next to the review it answers. Only after the user says yes, call `reply_to_review` with the `reviewId` and `text`. That posts publicly on Google or Facebook under the business's name. If the user wants someone to approve it in Synup first, pass `draft: true` to save it unsent.
- Keep replies short and specific to what the reviewer said. Never include private details such as phone numbers, appointment facts or health information.

### Plan and schedule posts

- `list_posts`: existing posts for a location or a client.
- `list_publish_targets`: the connected profiles a location's post can go to.
- `create_post` **publishes immediately** unless you pass `draft: true` (saved in Synup, not published) or `scheduledFor` (a future ISO 8601 time). Use a draft, or a schedule the user has confirmed including the time zone. Publish now only when they ask for it.
- If the response says a platform has no connection, or that required fields are missing, tell the user which platform or field. Don't report it as a failure.
- `update_post`: changes a draft or scheduled post. Only the fields you send change.

### Check rankings

- `get_ranking_overview`: how a location ranks on Google for its tracked keywords, month by month.

## When something goes wrong

- **Unknown tool:** look the action up again, in the tool list or with `search_os_tools`.
- **Access or plan refusal:** explain it. The user fixes it in Synup.
- **Rate limit exceeded:** the error says how many seconds to wait (retry-after). Wait that long before any more Synup calls, instead of retrying in a loop.
