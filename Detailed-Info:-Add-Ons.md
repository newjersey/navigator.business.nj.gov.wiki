Add-Ons should look like this:
```
[
  {
    "step": "<step id>",
    "weight": <number>,
    "task": "<task filename>"
  }
]
```

The `[ ]` at the top and bottom indicate this is a *list* of objects. Each object is enclosed in `{ }` and every object has three *properties* - "step", "weight", and "task"

- `step` should be the ID of the step that this task belongs in. See the `generic` roadmap for step IDs.
- `weight` is a number that represents the order of the task in that step. Lower numbers come first
- `task` should be the filename of the task details, which can be found (or created) in the `tasks` folder.

An example Add-On file. This example has 2 objects in it. You can just 1, or as many as you want.
```
[
  {
    "step": "lease-and-permits",
    "weight": 50,
    "task": "floor-plan-approval-doh"
  },
  {
    "step": "lease-and-permits",
    "weight": 10,
    "task": "food-safety-course"
  }
]
```