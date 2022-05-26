Welcome to the **business.nj.gov** wiki!

🚀 🔧 [View the DEV site](https://dev.navigator.business.nj.gov/)

🚀 🧱  [View the STAGING site](https://staging.navigator.business.nj.gov/)

🚀 🎉  [View the PROD site](https://navigator.business.nj.gov/)

🪨  [Milestones](https://github.com/newjersey/navigator.business.nj.gov/milestones)

🔬  [Discovery Board](https://github.com/newjersey/navigator.business.nj.gov/projects/2)

🗂️  [Sprint Delivery Board](https://github.com/newjersey/navigator.business.nj.gov/projects/1)

🎨  [Figma designs](https://www.figma.com/files/project/23724667/Business-First-Stop)

🎨  [Story Book](https://github.com/newjersey/navigator.business.nj.gov/wiki/Story-Book)

🔐 [Deadlinks page](https://dev.d1fxpe8xsdfr62.amplifyapp.com/mgmt/deadlinks) (restricted-access)

## Detailed Guides

[How to add/edit roadmap/task content](https://github.com/newjersey/business.nj.gov/wiki/Changing-or-Adding-Roadmaps-and-Tasks-Content)

[How to add/edit contextual info](https://github.com/newjersey/business.nj.gov/wiki/Changing-or-Adding-Contextual-Info)

[How to edit site copy](https://github.com/newjersey/business.nj.gov/wiki/Changing-or-Adding-Site-Copy)

# Copy Edits - Quick Reference

## Links to folders
- [roadmaps/tasks folder](https://github.com/newjersey/business.nj.gov/tree/main/content/src/roadmaps)
- [general site copy folder](https://github.com/newjersey/business.nj.gov/tree/main/content/src/display-content)

## Tasks Template

**Filename:** `task-all-lowercase-and-hyphenated.md`

```
---
id: "task-id-can-be-anything"
urlSlug: "lowercase-hyphenated-will-show-in-browser"
name: "The Name of the Task"
callToActionLink: "www.example.com"
callToActionText: "Read the Requirements"
---

## I am a header text

I am a paragraph text with a `contextual info|id-of-contextual-info` link in it.

||
|---|
| **Destination:** City Clerk |

[I am an external link](www.nj.gov)
```

## Contextual Info

Add it to any markdown file contents with: `` `contextual info|id-of-contextual-info` ``

### Template

**Filename:** `id-of-contextual-info.md`

```
---
---

### I am a header

I am a **bolded** paragraph text with a `contextual info|id-of-contextual-info` link in it
and [an external link](www.nj.gov) in it.
```

## Add-Ons Template

**Filename:** `home-contractor.json`

```
[
  {
    "step": 4,
    "weight": 50,
    "task": "floor-plan-approval-doh"
  },
  {
    "step": 4,
    "weight": 10,
    "task": "food-safety-course"
  }
]
```

## Modifications Template

**Filename:** `cosmetology.json`

```
[
  {
    "taskToReplaceFilename": "check-site-requirements",
    "replaceWithFilename": "check-site-requirements-cosmetology"
  }
]
```

## Reminders

When editing files with *template syntax* that looks like `${someWordsHere}`, do **not** change the name of that text, just rearrange the text around it. For example:
```
stepXofYTemplate: "Step ${currentPage} of ${totalPages}",
```

This **can** become `You are on step ${currentPage}` (example of changing the text, CORRECT)
But **cannot** become `Step ${page} of ${somethingElse}` (example of changing the variable names, INCORRECT)