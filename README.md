# Static Calendar
Calendar Application using CSV to update Full Calendar interface in Quasar

# CSV format example
Start,End,Title,Description,Group,Location

12/1/2026 3:00 AM,1/1/2027 3:00 PM,Meeting,Discussion Meeting,District,My Home

cloudflare deployment

root folder: /calendar-project

output folder: /dist/spa

build command: npm run build

project setup

node.js

npm install -g @quasar/cli

npm init quasar

npm install --save @fullcalendar/vue3 temporal-polyfill

quasar dev

## Third-Party Dependencies

This project uses the following open-source libraries:

| Dependency | Purpose | License |
|---|---|---|
| [Vue.js](https://vuejs.org/) | Frontend framework | MIT |
| [Quasar](https://quasar.dev/) | UI framework | MIT |
| [FullCalendar](https://fullcalendar.io/) | Calendar and event management | MIT |
| [FullCalendar Vue 3](https://fullcalendar.io/docs/vue) | Vue 3 integration | MIT |

All third-party libraries retain their respective copyrights and licenses.

Please refer to each dependency's official repository for its complete licensing information.