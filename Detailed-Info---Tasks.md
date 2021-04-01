Tasks should look like this:
```
{
  "id": "<task id (matches filename)>",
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