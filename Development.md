## Dynamic Data with JSONB

At the core of Helvellyn are the Template and Entity models. Each template describes a schema for a set of entities. This is achieved by storing an array of `fields` on the template. These fields are then referenced when creating an entity, and the subsequent attributes stored in a `data` field on that model.

### @template.fields

```json
[
  {name: 'Title', slug: 'title', type: 'String'},
  {name: 'Content', slug: 'content', type: 'Rich Text'}
]
```

### @entity.data

```json
{
  title: 'My First Post',
  content: '<p>This is my first content entry.</p>'
}
```