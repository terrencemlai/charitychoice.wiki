### `session`
* `POST /api/session` - log in for teachers (#create)
* `DELETE /api/session` - log out for teachers (#destroy)

### `projects`
* `GET /api/projects` - returns relevant projects based on filters from search page (#index)
* `GET /api/projects/:id` - returns individual project and its information (#show)
* `POST /api/projects` - creates a new project (#create)
* `PATCH /api/projects/:id` - edits a project (#edit)
* `DELETE /api/projects/:id` - removes a project (#destroy)

### `donations`
* `POST /api/projects/:project_id/donations` - creates a new donation for the given project

### `teachers`
* `GET /api/teachers/:id` - returns individual teacher and their projects (#show)
* `POST /api/teacher` - allows a teacher to create a new account (#create)
* `PATCH /api/teacher/:id` - allows a teacher to edit their project (#edit)
* `DELETE /api/teacher/:id` - removes a project (#destroy)

### `responses`
* `POST /api/projects/:project_id/donations/:id` - allows teacher to create a single response to a donation to their project (#create)
* `PATCH /api/projects/:project_id/donations/:id` - allows teacher to edit their response to a donation to their project (#edit)
* `DELETE /api/projects/:project_id/donations/:id` - allows teacher to delete their own response to a donation (#destroy)

### `favorites`
* `POST /api/projects/:id/favorites` - allows visitor to favorite project for email updates (#create)
* `DELETE /api/projects/:id/favorites` - allows visitor to unsubscribe from email updates (#destroy)

### `schools`
* `GET /api/schools/:id` - returns an individual school's information, projects and teachers
</br>NOTE: Assuming for now that the school list is managed by the organization, so users cannot add, edit or delete schools.