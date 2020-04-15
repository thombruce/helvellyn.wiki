## About

Workspaces are the first fundamental building block of Helvellyn's CMS. They provide the separation of sites and/or data between groups. In terms of a blogging CMS, these would be your individual blogs.

## Attributes

| Attribute | Type    | Access |
| --------- |:-------:| ------:|
| id        | integer | public |
| user_id   | integer | public |
| title     | string  | public |
| slug      | string  | public |
| token     | token   |  admin |

## Relationships

- Created by
- Users
- Templates