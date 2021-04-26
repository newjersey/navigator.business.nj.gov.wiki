All of the editable site copy lives in [this directory](https://github.com/newjersey/business.nj.gov/tree/main/web/display-content).

It contains the following:
- `contextual-information` is the content for contextual info panels. See the detailed guide on how to use these in particular
- `onboarding` contains a markdown file for the copy shown on each page of the onboarding flow. See below for more info.
- `IndustryLookup` is a file that defines how each industry displays as human-readable text in the onboarding select and in the Grey Box on the roadmap page.
- `LegalStructureLookup` is a file that defines how each legal structure displays as human-readable text in the onboarding select and in the Grey Box on the roadmap page.

## Onboarding - copy changes

Each file is a `.md` Markdown file using [Markdown syntax](https://guides.github.com/features/mastering-markdown/)

At the top, they should have a "gray matter" metadata section with three dashes indicating its start and end. We have one optional metadata property for onboarding pages, which is the placeholder text for the input element. If there is no need for the element to have placeholder text (like a Select element), then this can be left blank (and any value would be ignored).

Example with gray matter:
```
---
placeholder: "Type a name"
---

### Business Name

What do you want to name your business? You can change this name again later.
```

Example without gray matter (note empty gray-matter section indicated by `---` lines)
```
---
---

### Industry

Which business industry can best describe your company?
```

## Industry and LegalStructure - copy changes

Don't change the structure of these files, but feel free to change anything in the right-hand value side of the "key": "value" pairs:

```
export const LegalStructureLookup: Record<LegalStructure, string> = {
  "sole-proprietorship": "CHANGE ME TO ANYTHING",
  ...
```
