---
name:
source:
cost:
base: equipments
---
<%*
const targetFolder = "notes/equipment";
if (!tp.file.path(true).startsWith(`${targetFolder}/`)) {
  await tp.file.move(`${targetFolder}/${tp.file.title}`);
}
-%>
