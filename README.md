# Aura — Your work, in focus

A responsive task-management workspace built with vanilla HTML, CSS and JavaScript.

## Features
- Overview dashboard and task completion metrics
- Kanban board: To do, In progress, Completed
- Create, edit and delete tasks
- Descriptions, priorities, due dates and project labels
- Drag-and-drop task status changes
- Board and list layouts
- Today, Upcoming and Completed views
- Search and sorting
- Create projects
- Dark and light appearance
- Browser localStorage persistence
- PWA manifest and basic offline shell caching

## Run
Open index.html in a browser. For PWA installation and service-worker support, serve the folder through a local static server or deploy to an HTTPS host.

## Current data model
This first version stores data in the current browser using localStorage. It does not yet include authentication, cloud sync, multi-user workspaces or cloud backup. Clearing browser site data may remove locally stored tasks.

## Next milestones
1. Authentication and cloud database sync.
2. Team workspaces, invitations and task assignment.
3. Comments, activity history, notifications and recurring tasks.
4. Automated tests and deployment configuration.
