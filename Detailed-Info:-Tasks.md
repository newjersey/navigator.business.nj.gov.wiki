Tasks should look like this:
```
---
id: "<task id (matches filename)>"
name: "<user-facing task name>"
destinationText: "<optional user-facing destination for task>"
callToActionLink: "<optional destination URL of Call To Action button>"
callToActionText: "<optional custom call to action text for button>"
---

Task content here in markdown format
```

This is a **Markdown** file (file extension `.md`). It contains two sections. At the top of the file is pairs of labelled information enclosed in three dashes `---` on top and bottom. This is known as the files "gray matter" and can be thought of like its metadata: information here can be read by the code and used to build the page. Our task expects the following gray matter properties:

- `id` is the constant ID of this task. **IMPORTANT** - this should match the filename and should NOT be changed.
- `name` is the task title that the user sees
- `destinationName` is the the destination name that the user sees. This should be an empty quotation marks `""` if does not exist
- `callToActionLink` is the URL for the CTA button. This should be an empty quotation marks `""` if does not exist
- `callToActionText` is the custom text for the CTA button. This should be an empty quotation marks `""` if does not exist (if there is a link but no CTA text, it will default to showing "Start Application")

Each should be listed in between the `---` lines, in the form `key: "value"` with no commas after each line.

The **content** of the task is Markdown formatted. Much like GitHub content, it can have styles and formats applied to it such as: headers, links, bold, italics, numbered lists, bullet lists, and more. There are many guides out there that are reference sheets and tutorials for writing in Markdown syntax. [Here's one to get you started](https://guides.github.com/features/mastering-markdown/).

An example Task file with all fields:
```
---
id: "check-site-suitability"
name: "Check Site Suitability"
destinationText: ""
callToActionLink: "https://www.njconsumeraffairs.gov/regulations/Chapter-28-Board-of-Cosmetology-and-Hairstyling.pdf"
callToActionText: "Read the Requirements"
---

Before selecting a location, verify that the site meets the Department of Consumer Affairs' Board of Cosmetology licensing guidelines. The Board will review your floorplan during the application review process to determine if a site meets board requirements, including considerations around bathroom access and an area designated for cleaning implements and tools, among other items.

To complete this step, you must have:
- Identified potential locations

After you complete this step, you will have:
- Floor plan of the tenant fit-out at your location, drawn to scale.
```

An example Task file with no data in the optional fields:
```
---
id: "business-description"
name: "Business Description"
destinationText: ""
callToActionLink: ""
callToActionText: ""
---

Describe your business, the specific product or service that you will offer and the features that make it special or different from your competitors.
```