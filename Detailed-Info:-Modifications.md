Modifications should look like this:
```
[
  {
    "step": "<step id>",
    "taskToReplace": "<task filename>",
    "replaceWith": "<different task filename>"
  }
]

```

The `[ ]` at the top and bottom indicate this is a *list* of objects. Each object is enclosed in `{ }` and every object has three *properties* - "step", "taskToReplaceFilename", and "replaceWithFilename"

- `step` should be the ID of the step that this task belongs in. See the `generic` roadmap for step IDs
- `taskToReplaceFilename` is the filename of the task that, for this situation, should be replaced in the roadmap (without the `.md`)
- `replaceWithFilename` is the filename of the task that, for this situation, should replace the "taskToReplaceFilename" fully in its content (without the `.md`)

An example Modification file. This example has 1 object in it. You can have just 1, or as many as you want.
```
[
  {
    "step": "due-diligence",
    "taskToReplaceFilename": "check-site-requirements",
    "replaceWithFilename": "check-site-requirements-cosmetology"
  }
]
```
