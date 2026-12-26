# Aura — Your work, in focus

A responsive, Lavender Breeze-inspired personal workspace built with vanilla HTML, CSS and JavaScript.

## Workspace sections
- Overview dashboard with task metrics, priority tasks, goal spotlight and recent activity
- My tasks with Kanban columns, filters, priority labels, due dates and drag-and-drop
- My day and Upcoming task views
- Monthly calendar with task due dates
- Notes with create, edit and delete
- Goals with target dates and editable progress
- Activity timeline
- Settings for light/dark appearance, workspace label and JSON backup export
- Working profile menu with profile, preferences, help and sign-out status
- Responsive layout, subtle transitions and mobile navigation
- PWA manifest and offline app shell

## Run
Open `index.html` in a browser. For PWA installation and service-worker support, serve the folder over HTTPS or a local static server.

## Data and privacy
Aura currently stores tasks, notes, goals, projects and activity in this browser using localStorage. The JSON export lets you create a local backup. There is no connected authentication, cloud database, multi-user collaboration or cross-device sync in this version. Clearing browser site data may remove locally stored information.

## Next milestones
1. Authentication and cloud database sync.
2. Team workspaces, invitations and task assignment.
3. Comments, notifications, recurring tasks and shared notes.
4. Automated tests and deployment configuration.
