# addons.mozilla.org listing copy

## Name
Conversation Search for Claude

## Add-on URL slug
conversation-search-for-claude

## Summary (250 char max)
Full-text search across every Claude conversation you've had. Syncs from claude.ai using your existing login, indexes everything locally in your browser, and shows every matching message. Follows your light or dark theme.

## Description
Claude's sidebar only searches conversation titles. This add-on searches everything you and Claude actually wrote.

**Features**
- Full-text search across all your Claude conversations, titles and message content
- Every matching message shown per conversation, with highlighted terms
- Sort by relevance, newest or oldest
- Incremental sync: only new or changed conversations are fetched after the first run
- Light and dark mode that follows your Firefox theme
- Ctrl+Shift+F to open the search drawer, Escape to close

**Privacy**
- Runs only on claude.ai
- Uses your existing claude.ai session. No extra login, no API key
- Everything is stored locally in your browser (IndexedDB). Nothing is sent anywhere else
- Clear the local index anytime from the storage menu in the drawer

**How to use**
Install, open claude.ai while logged in, and click the orange Search tab on the right edge of the page. The first sync can take a minute if you have a lot of conversations.

Open source (MIT): https://github.com/algers/claude-search-firefox
Based on smsaladi/claude-search. Not affiliated with or endorsed by Anthropic.

## Categories
Search Tools; Productivity

## Tags
claude, ai, search, chat history, productivity

## Support site
https://github.com/algers/claude-search-firefox/issues

## License
MIT License

## Privacy policy
Not required: the add-on declares no data collection (data_collection_permissions: none) and transmits nothing off the device.

## Notes to reviewer
- Content script runs only on https://claude.ai/*. It reads the lastActiveOrg cookie from the page and calls claude.ai's own conversation endpoints (/api/organizations/{org}/chat_conversations) with the user's existing session, via content.fetch so requests carry the page's origin.
- Fetched conversations are stored in IndexedDB on the claude.ai origin. No data is sent to any other host. No remote code, no eval, no minified or bundled code; the submitted files are the source.
- UI markup is built from static templates. All user-derived values pass through escapeHtml() and are inserted with DOMParser + replaceChildren (no innerHTML assignment).
- To test: log in to claude.ai with any account that has a few conversations, click the orange Search tab, type a word that appears in a message.
