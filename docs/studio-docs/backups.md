---
title: Backups & Rollback
sidebar_position: 135
sidebar_custom_props:
  badge: New
last_update:
  date: 2026-12-15
---

# Backups & Rollback

Etch Studio backs up every website automatically. From the dashboard you can roll a
website back to one of its backups, or restore a backup as a new website.

## What a backup contains

A backup holds **everything in the website**: pages, components, styles, content
records, settings, and the images in its Asset Manager.

Backups taken before December 14, 2026 don't include images. They're marked
**without images** in the list. Restoring one of them brings back everything
else and leaves the website's images as they are now.

Restoring a backup doesn't deploy your website. Your live site stays as it is
until you [deploy](./deploying/README.md) again.

## When backups are taken

- **Every hour**, if the website changed.
- **Before every rollback**, so you can undo it.

A website that hasn't changed isn't backed up again. Its last backup is still
up to date.

## How long backups are kept

| Backup                           | Kept for         |
| -------------------------------- | ---------------- |
| Any backup                       | At least 2 days  |
| The last hourly backup of a day  | At least 30 days |
| A backup taken before a rollback | At least 30 days |
| The newest backup                | Always           |

Older backups are deleted. When you delete a website, its backups are kept for
30 days. The dashboard can't restore a deleted website, so to get one back
within those 30 days, contact Etch Studio support.

## Restore a backup

Restoring is available to the website's owner and admins. Clients don't see it.

1. On the dashboard, find the website's card.
2. Select **Restore a backup**.
3. Choose **Roll back** or **New website**.
4. Pick a backup.
5. Select **Roll back** or **Restore**.

Backups are listed newest first. Each one is labeled:

- **Automatic**: an hourly backup.
- **Before rollback to _date_**: the website as it was just before someone
  rolled it back to the backup from _date_.

### Roll back

Rolling back replaces the website's content and images with the backup's. Its
[deployment settings](./deploying/README.md) stay as they are.

- **You can undo it** by rolling back to the newest **Before rollback to …**
  backup.
- **Nobody can have the website open in the builder** while you roll back.
- **Your live site doesn't change** until you deploy again.

### Restore as a new website

**New website** creates a copy of the backup alongside the original, which stays
untouched.

The new website isn't published and has no deployment settings. Connect it to a
host in **Settings → Deployment** before you deploy it.
