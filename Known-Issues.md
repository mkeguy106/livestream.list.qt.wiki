# Known Issues

## YouTube Subscriber-Only Chat Restrictions

**Issue:** When a YouTube stream has "Subscribers-only mode" enabled (e.g., "Messages from people who've subscribed for 20 minutes or longer"), the app cannot send messages even if you are a valid subscriber who can chat in the browser.

**Symptoms:**
- Error message: "Cannot send: Subscribers-only mode"
- You can read chat messages normally
- You can send messages in the YouTube browser popout chat

**Cause:** YouTube's subscriber-only chat requires browser-specific state (localStorage, ServiceWorker, or JavaScript-based checks) that cannot be replicated with standard HTTP requests. The app authenticates successfully (you appear logged in), but YouTube's server doesn't provide the necessary send endpoint for restricted chats outside of a real browser environment.

**Workaround:** When this error appears, the app shows an "Open in Browser" button. Click it to open the YouTube chat popout in your default browser, where you can send messages normally.

**Affected:** YouTube chats with subscriber/member-only restrictions. Unrestricted YouTube chats work normally.

**Status:** This is a YouTube platform limitation. A potential future solution would be to embed a full browser (QtWebEngine) for YouTube chat, but this adds significant complexity and resource usage.
