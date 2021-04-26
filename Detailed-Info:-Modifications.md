Modifications should look like this:
```
[
  {
    "step": "<step id>",
    "taskToReplace": "<task id>",
    "replaceWith": "<different task id>"
  }
]

```

The `[ ]` at the top and bottom indicate this is a *list* of objects. Each object is enclosed in `{ }` and every object has three *properties* - "step", "taskToReplace", and "replaceWith"

- `step` should be the ID of the step that this task belongs in. See the `generic` roadmap for step IDs
- `taskToReplace` is the ID of the task that, for this situation, should be replaced in the roadmap
- `replaceWith` is the ID of the task that, for this situation, should replace the "taskToReplace" fully in its content.

An example Modification file. This example has 1 object in it. You can have just 1, or as many as you want.
```
[
  {
    "step": "due-diligence",
    "taskToReplace": "check-site-requirements",
    "replaceWith": "check-site-requirements-cosmetology"
  }
]
```
