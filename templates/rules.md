---
name:
source:
base: rules
---
<%*
const targetFolder = "notes/rules";
if (!tp.file.path(true).startsWith(`${targetFolder}/`)) {
  await tp.file.move(`${targetFolder}/${tp.file.title}`);
}
-%>
