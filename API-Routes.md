<!-- ## Hobbies
-    A logged in user may add or remove a hobby to their own wheelhouse, adding it to the list of visible hobbies without causing a refresh/redirect. -->

    (edit paths as needed)
## Wheelhouse Statuses
-   A logged in user may change the Wheelhouse Status of any of their Hobbies, moving it to the corresponding Wheelhouse Status list (i.e. Want to Learn, Learning, Learned) or removing it from their Wheelhouse entirely.

    -   `POST /api/wheelhouses/:id/hobbies/:id`<!-- adding hobby to wheelhouse;; hobbies/:id comes from the hobbies table (not userhobbies) -->
    -   `PUT /api/wheelhouses/:id/hobbies/:id`
    -   `DELETE /api/wheelhouses/:id/hobbies/:id`<!-- removing from old status -->

-   A logged in user may view a list of Hobbies grouped according to hobby status from the Wheelhouse page without causing a refresh/redirect.
    -   `GET /api/wheelhouse/:status`

## Experiences
-   A logged in user may add, remove or edit one of their own Experiences, removing it from the list of visible Experiences without causing a refresh/redirect.

    -   `POST /api/hobbies/:id/experiences`
    -   `PATCH /api/experiences/:id`
    -   `DELETE /api/experiences/:id`

## Resources
-    A logged in user may add, remove or edit a resource to one of their own hobbies, adding it to the list of visible resources without causing a refresh/redirect.

    -   `POST /api/hobbies/:id/resources`
    -   `PATCH /api/resources/:id`
    -   `DELETE /api/resources/:id`
