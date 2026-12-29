# Tab Navigation

A tab navigator switches among a small set of top-level destinations. Tabs usually represent peer sections, such as Home, Search, and Profile; they are not a replacement for a detail-screen stack.

- Keep labels and icons understandable and accessible.
- Preserve expected tab state when switching sections.
- Nest stacks under tabs only when the UX calls for independent detail flows.
- Account for platform conventions, safe areas, badges, and keyboard presentation.

Exact package setup and navigator APIs vary by React Navigation version. **Exercise:** Create three tabs and add a detail screen to one tab without making the detail screen a top-level tab.