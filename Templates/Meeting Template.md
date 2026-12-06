<%*
const teams = {
  software:   ["George Happold", "Oluwaseyi Jesusanmi", "Adam Rehman", "Dana Hunka", "Ella Bennison", "Immanuel James Sounthonevichit"],
  electronic: ["Dexter Shepherd", "Yuting Shen", "Lucci Feng", "Simi Jeyachandran"],
  mechanical: ["Zoe Mills", "Benjamin Stevens", "Gary Isherwood"],
  mascot:     ["Richerd Joseph"],
  staff:      ["Andy Philippides", "Nicolas Herzig", "James Knight", "Nashil Sowaruth", "Aymen Bedjaoui"],
};
const team = Object.values(teams).flat();

const date = await tp.system.prompt("Meeting date? (YYYY-MM-DD)", tp.date.now("YYYY-MM-DD"));
const time = await tp.system.prompt("Meeting time? (HH:mm)", "14:00");
const group = tp.file.folder();

let picked = [];
while (true) {
  const left = team.filter(p => !picked.includes(p));
  if (left.length === 0) break;
  const groupOpts = Object.keys(teams).map(t => `All ${t}`);
  const choice = await tp.system.suggester(
    ["Done", ...groupOpts, ...left],
    [null, ...Object.keys(teams).map(t => "team:" + t), ...left],
    false, "Who's invited?"
  );
  if (!choice) break;
  if (choice.startsWith("team:")) {
    teams[choice.slice(5)].forEach(p => { if (!picked.includes(p)) picked.push(p); });
  } else {
    picked.push(choice);
  }
}

const title = `${date} ${group}`;
await tp.file.rename(title);
-%>
---
date: <% date %>
time: "<% time %>"
group: <% group %>
attendees:
<% picked.map(p => `  - ${p}`).join("\n") %>
---
# <% title %>

## Attendance
<% picked.map(p => `- [ ] ${p}`).join("\n") %>

## Agenda
1. 

## Minutes


## Actions
- [ ] who: