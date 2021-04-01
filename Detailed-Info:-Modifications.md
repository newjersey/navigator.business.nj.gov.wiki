Modifications should look like this:
```
[
  {
    "step": "<step id>",
    "task": "<task id>",
    "type": "description_replace",
    "content": "<content here>"
  }
]

```

The `[ ]` at the top and bottom indicate this is a *list* of objects. Each object is enclosed in `{ }` and every object has four *properties* - "step", "task", "type", and "content"

- `step` should be the ID of the step that this task belongs in. See the `generic` roadmap for step IDs
- `weight` is a number that represents the order of the task in that step. Lower numbers come first
- `type` represents what *type* of modification to do. **IMPORTANT** - right now we **only** support `description_replace` as a type. If we want to do other modifications besides replacing the description text of a task, we need a story for that.
- `content` is the new text content that the description will be replaced with

An example Modification file. This example has 2 objects in it. You can just 1, or as many as you want.
```
[
  {
    "step": "due-diligence",
    "task": "research-insurance-needs",
    "type": "description_replace",
    "content": "Some new content here"
  },
  {
    "step": "lease-and-permits",
    "task": "food-safety-course",
    "type": "description_replace",
    "content": "More different content here"
  }
]
```
