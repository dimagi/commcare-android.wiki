To keep our repository organized and easy to navigate, our team follows a simple, consistent Git branch naming convention.

### Format

```
[ticket-number]-[short-description]
```

### Details

- **ticket-number** - The associated JIRA ticket number (e.g. `ABC-123`). Exclude this if there is no related JIRA ticket.
- **short-description** - A brief, lowercase, hyphen-separated summary of the change being made.

### Examples

```
ABC-123-fix-login-crash

ABC-456-add-settings-screen

ABC-789-update-api-timeout
```


### Why We Use This Convention

- **Consistency** – All branches follow the same predictable structure.
- **Clarity** – It’s immediately clear what work a branch represents.
- **Traceability** – Easy to link code changes back to their JIRA tickets.
- **Collaboration** – Improves readability in pull requests, reviews, and Git history.

Following this convention helps keep our workflow clean, searchable, and team-friendly.
