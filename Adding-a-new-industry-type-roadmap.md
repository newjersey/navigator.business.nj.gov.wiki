# Navigating GitHub

First, visit to the [roadmap directory](https://github.com/newjersey/business.nj.gov/tree/dashboard/web/roadmaps) on the GitHub site.

This sorts roadmap data into folders:
- the `add-ons` folder contains files that add tasks onto the roadmap for specific circumstances
- the `modifications` folder contains files that *modify* existing/generic tasks (as opposed to adding new tasks - for example, text changes)
- the `tasks` folder contains task details files
- the `generic` folder is special and contains the generic roadmap (which lays out steps) and the generic tasks (which are formatted like add-ons)

# File structure

Each folder holds files that all have the same structure (except for generic, which is special)

## Add-Ons

Add-Ons should look like this:
```
[
  {
    "step": "<step id>",
    "weight": <number>,
    "task": "<task id>"
  }
]
```

The `[ ]` at the top and bottom indicate this is a *list* of objects. Each object is enclosed in `{ }` and every object has three *properties* - "step", "weight", and "task"

- `step` should be the ID of the step that this task belongs in. See the `generic` roadmap for step IDs.
- `weight` is a number that represents the order of the task in that step. Lower numbers come first
- `task` should be the ID of the task details, which can be found (or created) in the `tasks` folder.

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

## Modifications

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

## Tasks

Tasks should look like this:
```
{
  "id": "<task id>",
  "name": "<user-facing task name>",
  "description": "<user-facing task description>",
  "destination": {
    "name": "<user-facing destination for task>",
    "link": "<destination URL of Start Application button>"
  },
  "to_complete_must_have": [
    "<user-facing dependency text>"
  ],
  "after_completing_will_have": [
    "<user-facing outcome text>"
  ]
}

```

The `{ }` at the top and bottom indicate this is a single *object*. It has the following properties:

- `id` is the constant ID of this task. **IMPORTANT** - this should match the filename and should NOT be changed.
- `name` is the task title that the user sees
- `description` is the task description that the user sees
- `destination` is an object with two properties:
    - `name` is the the destination name that the user sees. This should be an empty quotation marks `""` if does not exist
    - `link` is the URL to the destination site. This should be an empty quotation marks `""` if does not exist
- `to_complete_must_have` is a comma-separated list of text items to have. Each will be shown to the user as a bullet point. If there are none, leave it as two brackets to create an empty list: `[]`
- `after_completing_will_have` is a comma-separated list of text item outcomes. Each will be shown to the user as a bullet point. If there are none, leave it as two brackets to create an empty list: `[]`

An example Task file with all fields:
```
{
  "id": "alternate-name",
  "name": "Register Your Alternate Name",
  "description": "Since you want to create a name different from your legal name, you'll need to register an Alternate Name with the division of Revenue.",
  "destination": {
    "name": "Division of Revenue",
    "link": "https://www.nj.gov/treasury/revenue/altname.shtml"
  },
  "to_complete_must_have": ["Entity ID", "Desired Alternate Name"],
  "after_completing_will_have": ["Alternate Name"]
}
```

An example Task file with no data in the optional fields:
```
{
  "id": "alternate-name",
  "name": "Register Your Alternate Name",
  "description": "Since you want to create a name different from your legal name, you'll need to register an Alternate Name with the division of Revenue.",
  "destination": {
    "name": "",
    "link": ""
  },
  "to_complete_must_have": [],
  "after_completing_will_have": []
}
```

# Finding IDs

## Step ID Reference

**Step 1 - Create a Business Plan**
id: `create-business-plan`

**Step 2 - Due Diligence**
id: `due-diligence`

**Step 3 - Form & Register Your Business** 
id: `register-business`

**Step 4 - Sign Your Lease and File Licenses & Local Permits**
id: `lease-and-permits`

## Task IDs

Visit the [task directory](https://github.com/newjersey/business.nj.gov/tree/dashboard/web/roadmaps/tasks) and find the file that corresponds to the task you are referencing. It's filename is the task ID (if you remove the `.json` part). Additionally, if you open the task file, you can find its ID as a property at the top of the file.

# Changing / Adding Content

## Find the directory

Navigate to the correct place [in the roadmap directory](https://github.com/newjersey/business.nj.gov/tree/dashboard/web/roadmaps)

- If you're changing the info that would show up on a Task page, or adding a task that does not yet exist, choose `tasks`
- If you're adding or changing which tasks correspond to different situations (like "physical location" tasks), choose `add-ons`
- If the situation calls for changing an existing Task's default text, choose `modifications`
- If you want to change the generic roadmap, choose `generic`

## If changing a file

1. Click the file you want to change
2. Click the edit icon on the right side of the screen
3. Change the content or add new content to the file. Use the File Structure section above for reference.

## If adding a new file
1. Start in the directory where the file should be added
2. Click the `Add file` button near the top right. Choose "Create new file"
3. Name your file.  Use hyphens to separate words (no spaces allowed) and end the name with the file format `.json`. **If it's an Add-On or Modification**: be descriptive about the situation in which it gets applied (ie, `home-contractor`). **If it's a task**: The file name should be the same as the ID.
4. Add your content. Make sure it matches the structure for the directory that the file exists in - see the File Structure section above.

## Validating and saving changes
1. When you're done with the content, copy the *entire file contents* and visit this [JSON validator site](https://jsonlint.com/)
2. Paste the file contents and click `Validate JSON`. If it's valid, you're good. If not, it will highlight the line with the problem. The bottom of this document is a cheatsheet for common JSON problems.
3. Visit this [JSON prettifier site](https://jsonformatter.org/json-pretty-print). Paste the valid JSON on the left and click "Make Pretty" in the middle of the screen. Replace your contents with the pretty-printed contents it generates on the right.
4. Make sure the JSON in the GitHub editor is the valid, pretty version. In the "Commit" box at the bottom, add some descriptive text to explain the change. If it's relevant to a story, put the number in brackets in the message. For example: *Add new tax registration task [#55]*
5. Click the green "Commit" button

# Notes

When editing Add-Ons and Modifications, ensure that the task ID and step ID are spelled correctly and exist.

When adding a new Add-On or Modification, let Anne know afterwords. It will need some additional code before it shows up in the application.

If you want to change the **generic** roadmap in `generic.json`:
- Changing text (ie, what a description or title says) can be done in the same change process as above
- Changing the *structure* (ie, adding or rearranging steps) - please talk to Anne about it first.

# Common JSON errors

Beware of these common problems with validating JSON:

### Unpaired quotation marks
Everyone needs to have a buddy. Here, "lease-and-permits" is missing its closing buddy and "task" is missing its opening buddy.
```json
[
    {
      "step": "lease-and-permits,
      "weight": 50,
      task": "floor-plan-approval-doh"
    }
]
```

### Unpaired object brackets
Everyone needs to have a buddy. Here, we're missing a closing `}`
```json
[
  {
    "step": "lease-and-permits",
    "weight": 50,
    "task": "floor-plan-approval-doh"
]
```

### Unpaired list brackets
Everyone needs to have a buddy. Here, we're missing an opening `[`
```json
  {
      "step": "lease-and-permits",
      "weight": 50,
      "task": "floor-plan-approval-doh"
    }
]
```

### Trailing commas for lists
The last item in a list should not have a comma after it. Here, the `},` comma should be removed
```json
[
  {
    "step": "lease-and-permits",
    "weight": 50,
    "task": "floor-plan-approval-doh"
  },
]
```

### Trailing commas for properties
The last property in an object should not have a comma after it. Here, the `"floor-plan-approval-doh",` comma should be removed
```json
[
  {
    "step": "lease-and-permits",
    "weight": 50,
    "task": "floor-plan-approval-doh",
  }
]
```

### Missing commas for properties
There should be a comma between properties. Here, `"step": "lease-and-permits"` neeeds a comma after it.
```json
[
  {
    "step": "lease-and-permits"
    "weight": 50,
    "task": "floor-plan-approval-doh"
  }
]
```

### Missing commas for lists
There should be a comma between items in a list. Here, we need a comma after the closing `}` for the first object.
```json
[
  {
    "step": "lease-and-permits",
    "weight": 50,
    "task": "floor-plan-approval-doh"
  }
  {
    "step": "lease-and-permits",
    "weight": 10,
    "task": "food-safety-course"
  }
]
```

### Missing/incorrect quotation marks
All text should be enclosed in `"`. Single quotes (`'`) are not valid. Here, `'step'` and `floor-plan-approval-doh` are both incorrect. Note: weight does not need quotation marks because it is a number, not text.
```json
[
  {
    'step': "lease-and-permits",
    "weight": 50,
    "task": floor-plan-approval-doh
  }
]
```