---
tags:
  - status/blog/draft
publish: true
Topics:
  - "[[Productivity]] "
---
# Personal Website Workflow 

My motivation for personal website using obsidian and quartz was to move away from cloud service such as notion despite its convenience. 

## Tasks

- [ ] **1. Understand the commit pipeline: private vault → public Quartz** (first: until it works, edits to this note can't reach the site)
	- [ ] Trace each step: vault commit → GitHub Action → `filter_publish.py` → public repo → GitHub Pages build
	- [ ] Know what crosses the boundary: only `publish: true` notes and the attachments they embed
	- [ ] Point the vault workflow at the live repo (`eric-hur-21.github.io` / `main`, not `Ericverse` / `v5`)
	- [ ] Test: change this note, push, see it on the site
- [ ] **2. Map the website's structure**
	- [ ] List the pages, folders and URLs the site has now
	- [ ] Decide the structure I want
- [ ] **3. Restyle the Quartz CSS** (after 2)
	- [ ] Pick a theme; ask Claude for 5 versions of it
	- [ ] Refine the metadata: title, description, footer, homepage


### Log

Currently, I'm streamlining the workflow of updating git push to my obsidian git account which will automatically trigger git account for quartz. 

One of the trouble I have been getting into is updating my obsidian
1. I need to commite + push my obsidian first 
2. then I can pull the updated website. 

@ 18:37_09-05-2026 Update the root of the website folder 

Okay I will been updating the github the current folder is pointing at. (eric-quartz-public)
- Current: pointing at Eriverse which is forked repo from quartz
- Change: point to github.io repo instead. 

Quartz give you three core areas to alter designs
- Quartz is built ontop of React 
- **Quartz is built using Node.js, TypeScript, and Preact (a lightweight version of React).**

The Quartz Engine: Who does what?

| Technology                | What it does in Quartz                                                                                                                             |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🟢 **Node.js**            | The **Engine**. It runs in your terminal to read your Markdown files, organize your folders, and output the final HTML files.                      |
| 🔵 **TypeScript (`.ts`)** | The **Blueprint**. It contains all the configuration rules and settings ensuring your layout and design options connect together without breaking. |
| ⚛️ **Preact (React)**     | The **Bricks**. It defines the interactive components (the Graph, the Explorer sidebar, Dark Mode) using modular, modern web blocks.               |
| 🎨 **Sass (`.scss`)**     | The **Paint**. It controls the exact CSS styling, spacing, and design aesthetics of those blocks.                                                  |


---
# Obsidian Template Setting

# GitHub Pages

I have obsidian, quartz and GitHub all setup. However, I believe I don't have the custom domain setup. When I search my name it will mainly be github.io. 

# Quartz5.0v set up 

Here is where to customize 
1. `quartz.config.yaml`
2. 


---
### Version 
@ 22:24_08-19-2026 