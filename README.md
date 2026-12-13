# static_calendar
Calendar Application using CSV to update Full Calendar interface in Quasar

# CSV format example
Date,Start,End,Title,Description,Group,Location
2026/12/1,2:00 PM,3:00 PM,Meeting,Discussion Meeting,District,My Home

setup
node.js

npm install -g @quasar/cli
npm init quasar
npm install --save @fullcalendar/vue3 temporal-polyfill
quasar dev