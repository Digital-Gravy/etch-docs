---
title: Changelog
sidebar_position: 402
---

# Changelog

Every change shipped to Etch Studio, newest first.

## December 15, 2026 {#2026-12-15}

- **Backups and rollbacks**

  Etch Studio now backs up your websites automatically. To go back to an earlier version, open **Restore a backup** from the website's card on the dashboard, pick a backup and choose **Roll back**. You can undo a rollback, because the website is backed up first.

  To keep the current website as it is, choose **New website** to restore the backup as a separate copy.

  [Read how backups and rollbacks work,](https://docs.etchwp.com/studio/backups) including what happens to your images.

## December 10, 2026 {#2026-12-10}

- **Vendor Default Preset for compression**

  Previously, enabling **Compress Images on Upload** required you to create and assign a compression preset first. This caused issues for users who didn’t have one.

  A **default preset** is now available. It saves images as WebP with 75% compression, without resizing them.

  You can select your own preset instead—or delete the default if you don’t need it.  
  Choose a preset directly below the Compress Images on Upload setting.

## December 1, 2026 {#2026-12-01}

- **Studio updates now live here**

  Etch Studio's changelog has moved to Quackback, alongside feedback and support.

  Read new announcements and browse earlier releases here. Look for the **Etch Studio** label to distinguish Studio updates from Etch WP updates.

  Where an update addresses feedback from the Etch Studio board, we've linked the request so you can follow it through to release.

## November 30, 2026 {#2026-11-30}

- **Compress images automatically on upload**

  Turn on **Compress Images on Upload** in **Settings → General**, choose a preset, and images you upload in the Asset Manager are compressed right away.

  Animated images, and images the preset wouldn't make smaller, stay as they are.

  Compressed images keep their color profile, so photos from phones and cameras no longer look duller after compression.

## November 27, 2026 {#2026-11-27}

- **Clearer deployment setup and progress**

  New websites are ready to deploy with less setup, and **Deployment settings** show what still needs attention.

  When you deploy, Studio shows each step as it runs, with a progress bar and counts of pages built and files uploaded. It also tells you when a domain could not redirect to your primary domain.

  Deployment progress arrived on November 18; setup improvements followed on November 27.

## November 24, 2026 {#2026-11-24}

- **Feedback and support without leaving Studio**

  Ask for help and leave feedback without leaving the builder. Open **Feedback &amp; Support** at the bottom of the sidebar.

  You're already signed in with your Studio account, so there's no separate support login.

## November 16, 2026 {#2026-11-16}

- **Let AI agents configure Automatic.css**

  AI agents can now turn Automatic.css on and change its settings, including brand colors, fonts, content widths and buttons.

  Instead of writing CSS over your configuration, agents can work with Automatic.css itself. Every change stays editable in the Automatic.css dashboard.

## November 13, 2026 {#2026-11-13}

- **Duplicate websites from the dashboard again**

  You can copy a website from its card on the dashboard again.

  Use a copy as a starting point for another website or as a manual safety copy before making changes. This restores website duplication; it doesn't add automatic backups or revision history.

## November 12, 2026 {#2026-11-12}

- **See who's editing and hand over control**

  Studio shows when someone else—or another of your tabs—has a website open. You can see this in the builder's action bar and on each website's dashboard card.

  When several people have a website open, only one can save. The others can see who's editing and ask for control.

  **If the editor doesn't answer a control request within 30 seconds, control passes to the requester and the previous editor loses anything they hadn't saved.**

  An AI agent working on a website asks for editing control before it writes and hands it back when it finishes.

  Presence arrived on November 5, editing control on November 11, and dashboard presence and agent control on November 12.

- **Preview the builder as your client**

  Use **View as client** to see a client's editing experience, then switch back to your admin view.

  Show content only while a client edits the website, or while you preview it as a client, with a condition on `environment.clientEditor`.

  Published sites now render with `environment.current` set to `"frontend"`, so content intended only for the builder no longer appears on them.

  Client preview arrived on November 11; client-only conditions and the published-site fix followed on November 12.

## November 11, 2026 {#2026-11-11}

- **Builder fixes**

  - **November 11 — Quick Notes:** notes stay in view when you hover over an element extending beyond the canvas.
  - **November 5 — Client component highlights:** hovering inside a component highlights the component rather than its individual elements.
  - **November 4 — Component reordering:** while editing a component, you can drag its elements into a new order in the Structure panel again.

## November 10, 2026 {#2026-11-10}

- **Better AI guidance and configurable BEM naming**

  Agents connected through the AI Connector now receive guidance on building pages the Etch way before they start: sections and containers, dynamic images, styles, components and SEO.

  Misspelled settings get clearer errors instead of silently changing nothing.

  In **Settings → AI**, choose whether agents use BEM class names. BEM naming is on by default and stays on while Automatic.css is enabled.

## November 3, 2026 {#2026-11-03}

- **Build Content Hub fields faster with presets and copy & paste**

  In the Content Hub's **Fields** view, open the **···** menu next to a content type's name to:

  - Add a ready-made set of fields.
  - Copy fields from one content type to another.
  - Delete all fields at once.

- **More flexible dynamic content and lighter queries**

  ### Fall back to another value

  Use `??` or `||` in a dynamic expression. For example, `{this.fields.metaTitle || this.title}` uses the page title when the meta title is empty.

  ### Cleaner field keys

  New Content Hub fields get camelCase keys, such as `heroImage`. Field keys can no longer contain hyphens.

  ### Leave unused content out of queries

  Pass `omit` to `queryContent()` in a JavaScript data source to leave parts of each item out, including linked items. For example, `omit: ['content']` skips page content, so a menu or listing that only needs titles and slugs loads far less.

  Fallback expressions and field-key changes arrived on October 29; query omissions followed on November 3.

## November 2, 2026 {#2026-11-02}

- **Deploy your site through the AI Connector**

  Agents connected through the AI Connector can now deploy your site to Cloudflare.

  Ask your agent to deploy as part of its workflow, rather than switching back to Studio to start the deployment yourself.

## October 30, 2026 {#2026-10-30}

- **October fixes and improvements**

  - **October 28 — Canvas scrolling:** clicking a block no longer scrolls the page. Selecting a block in a loop scrolls to its nearest copy.
  - **October 27 — Link editing:** clicking into a link's text keeps it editable instead of dropping out on the first click.
  - **October 27 — Canvas outlines:** only the block under your pointer is outlined, and component parts no longer look separately selectable.
  - **October 25 — Icons:** image, duplicate and edit icons were refreshed, with clearer ordering for Content Hub item actions.
  - **October 24 — Sidebar:** a dedicated Builder button and clearer indications of the open area and unavailable areas.
  - **October 22 — Errors:** failed settings saves and actions your role doesn't allow explain why.
  - **October 22 — File uploads:** files other than images, video, audio or PDFs download instead of opening in the browser.
  - **October 22 — Asset names:** renaming or replacing an asset with an already-taken name shows an error instead of breaking it.
  - **October 21 — Search preview:** the preview no longer jumps around while loading.
  - **October 20 — Settings:** saved settings reload the site with the new values right away.
  - **October 20 — Cloudflare:** connecting Cloudflare links it to the correct workspace.
  - **October 20 — Saves:** failed saves and deletes show an error instead of appearing successful.
  - **October 20 — Canonical URLs:** special characters are escaped correctly.

## October 29, 2026 {#2026-10-29}

- **More control over SEO, redirects, and error pages**

  ### Page titles and search appearance

  Set page titles and meta descriptions in the Route Manager's SEO panel, using inherited defaults and route-specific overrides. Length guidance warns when the text your page will actually show is longer than search results display.

  New routes under the site root start with a title that puts each page's title before the site's. Social images can come from the media library, a URL or a dynamic expression.

  ### Canonical URLs and search visibility

  Generate canonical URLs automatically or override them per route. Make sure the public site URL is configured correctly. Canonicals are hints to search engines, not redirects.

  Use route-level search visibility to keep selected pages out of search results while leaving them available to visitors. Visibility can inherit from a parent route. This uses noindex instructions, not access control, and doesn't guarantee immediate removal of existing search results.

  ### Redirects and custom 404 pages

  Send visitors to an internal or external address with the redirect status you choose. Redirects take effect on the published site; this covers individual destinations, not wildcard or regex rules.

  Set a 404 page per route, or inherit one from its parent. Choose a content record rendered through the applicable template; selecting a template record directly isn't included.

  ### SEO through the AI Connector

  Connected agents can read and set route SEO, including titles, descriptions, social images, search visibility and redirects, and check the result across pages.

  These improvements shipped between October 20 and October 29.

## October 28, 2026 {#2026-10-28}

- **Invite clients to edit content—not your design**

  Give someone the **Client** role so they can update content and publish changes without code, design, structure or settings controls getting in the way.

  Clients can:

  - Edit existing page text and links.
  - Replace page images and their alt text, and update SVG icons.
  - Update component-instance properties.
  - Create and edit Content Hub items.
  - Publish changes.

  Content-type definitions and the website's design stay with the rest of the team. This is a fixed Client role, not configurable per-content-type or per-field permissions. It doesn't add content deletion, rich-text fields or a white-labelled client portal.

  Early client-editing fixes keep the editing popover inside the window, close it on outside clicks, and show a component's settings when editing something inside it.

  The Client role arrived on October 22, Content Hub and page-image editing on October 23, and further client-editing improvements through October 28.

## October 27, 2026 {#2026-10-27}

- **Publish pages from a data source**

  Add a data source to a dynamic route to publish a page for each item it returns.

  Template previews and the search preview use those items too, so you can work with the same data before publishing.

  [Read the routing documentation](https://docs.etchwp.com/studio/routing#pages-from-a-data-source).

- **Choose how you work in the Content Hub**

  The Content Hub offers **popover, drawer and fullscreen** views for editing content. Switch between them as you work; Studio remembers your preferred preview view.

  You can also search content types and items from the command palette and open them directly.

  Command-palette navigation arrived on October 23; the additional Content Hub views followed on October 27.

## October 22, 2026 {#2026-10-22}

- **Manage multiple workspaces and website access**

  Belong to more than one workspace and switch between them. Studio opens the last workspace you used.

  From the **Members** page, invite people, change their roles and choose which websites they can access—without sharing your login.

  Website access determines where a member can work; their role determines what they can do there. Removing someone from a workspace no longer deletes their account.

  These changes shipped between October 20 and October 22. Workspace switching isn't the same as switching between separate login identities.
