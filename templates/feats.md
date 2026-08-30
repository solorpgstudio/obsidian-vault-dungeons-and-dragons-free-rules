---
Name:
type: 
prerequisite:
source:
base: feats
---
<%*
const targetFolder = "notes/feats";
if (!tp.file.path(true).startsWith(`${targetFolder}/`)) {
  await tp.file.move(`${targetFolder}/${tp.file.title}`);
}
-%>

## Description
