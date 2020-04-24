## Dynamic Data with JSONB

At the core of Helvellyn are the Template and Entity models. Each template describes a schema for a set of entities. This is achieved by storing an array of `fields` on the template. These fields are then referenced when creating an entity, and the subsequent attributes stored in a `data` field on that model.

### @template.fields

```ruby
[
  {name: 'Title', slug: 'title', type: 'String'},
  {name: 'Content', slug: 'content', type: 'Rich Text'}
]
```

### @entity.data

```ruby
{
  title: 'My First Post',
  content: '<p>This is my first content entry.</p>'
}
```

## Adding Additional Field Types

Add the field type to the list of types available to the Template schema in `app/javascript/src/mixins/field_types.js`. If it requires a custom component, update the `fieldComponent()` computed value in `app/javascript/src/components/VDynamicField.vue`. Add the component type to the list of `VALID_FIELD_TYPES` in `app/models/concerns/fields_validator.rb`.

This has changed in a recent release but not by much. The Vue.js UI for Helvellyn can now be found here: https://github.com/thombruce/helvellyn.js. FieldsValidator remains in this repo.