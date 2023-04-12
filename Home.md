👋 Welcome to the Boxo wiki!  

# Purpose
This is in-progress but is intended for longer form documentation that doesn't need to go through the PR flow and that should be more discoverable than text in an issue.

# Pages
See the sidebar to the right for current content.

# Meta
## Why use Github wiki for documentation?

👍 Pros:
1. Have full audit/version history
2. Biases towards making changes/updates without incurring friction from the PR flow.  Documentation is an area that usually is less catastrophic if you mess up and also something developers take less enjoyment out of.  As a result, it makes sense to remove barriers here.
3. Can easily edit with multiple interfaces (including Github GUI)
4. Renders a highly visible table of contents by default so we don't spend time doing this manually or agreing on the markdown tool to do it for us.
5. Lives within Github where all the rest of the development work is done (no separate tool).
6. Can easily link to sub-sections of a document

➖ Cons:
TODO: discuss options to offset these.
1. Doesn't allow inline commenting
2. One can't easily get notifications of changes by "watching" the repo.

Other options that were considered:
* Notion
  - 👍 Nice editing interface for making more polished docs
  - 👍 Inline commenting capability
  - 👍 Notifications
  - ➖ Separate tool outside of github
  - ➖ Version history and revert isn't as clear/precise as with git
* Markdown files in a "docs" directory
  - 👍 Stay within github
  - 👍 Notification of changes
  - ➖ Friction of PR flow since we protect the main branch
  - ➖ Github rendering isn't as good since don't get nice/clear table of contents
* Github issues as docs
  - 👍 Stay within github
  - ~ Can add comments to the stream
  - ➖ Can't link to specific sections within text (can only link to a specific comment)
  - ➖ Clutters issue tracker and inflates the number of "open" issues