---
name: post-to-threads
description: Publish an approved text, photo, video or poll to Threads through Welder within its limits and options.
---

Start with `get_context` and find the Threads account with `list_accounts`. Welder does not generate media; you or the host do. Get media IDs through the workflow in the get-started skill: a local path, chat attachment or remote URL is not a media ID.

Threads takes text alone, photos, videos or a mix.

- Text: up to 500 characters. A text post can carry a link card (`options.threads.link_attachment`) or a poll with 2 to 4 options of up to 25 characters each (`poll`), not both together with media.
- Photos and videos: up to 20 in one post. Videos up to 5 minutes and 500 MB.

Write the way people talk there: one idea, a clear first line, no hashtag lists. One topic goes in `topic_tag`, without the # sign.

Use these options when the person wants them: `quote_post_id` to quote a post, `spoiler` to blur media until it is tapped, `alt_texts` in file order.

Reading and answering replies, building a thread from several connected posts, choosing who can reply, holding replies for approval and putting a link in the first reply depend on a permission Meta has not given Welder yet. Do not offer them; put a link in the text or in the link card.

Show the post before it goes live: caption, account, options and time. An explicit request to post those exact details authorizes it; ask only about missing or conflicting details. Call `validate_post` with the exact payload and resolve blocking issues before `create_post`; warnings do not block. If `validate_post` returns `outcome: "save_only"`, say the post can be saved but not posted yet, and ask whether to save it. If `create_post` returns `state: "saved_not_posted"`, say it is saved in Welder and not posted.

Keep one stable, non-secret `idempotency_key` for the same post and reuse it after a timeout. If the payload changes, validate again and use a new key. Never create a new post to retry an unclear result: ask the person to check the account first.

Use `create_post`, then `get_post`, and report the actual status with the link when there is one. Queued, processing, scheduled and saved are not published. If no public link is returned, say so; never build one from an ID.

To send the same post to other networks as well, add their accounts as targets and adapt the text with `options.<network>.caption` when `create_post` accepts it.
