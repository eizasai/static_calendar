<template>
  <q-page padding>
    <FullCalendar ref="calendarRef" :options="calendarOptions" />
    <q-dialog v-model="eventDialog">
    <q-card style="min-width: 300px">
      <q-card-section>
        <div class="text-h6">
          {{ selectedEvent?.title }}
        </div>
      </q-card-section>

      <q-card-section>
        <p><strong>Description:</strong> {{ selectedEvent?.description }}</p>
        <p><strong>Group:</strong> {{ selectedEvent?.group }}</p>
        <p><strong>Location:</strong> {{ selectedEvent?.location }}</p>
        <p><strong>Start:</strong> {{ selectedEvent?.start?.toLocaleString() }}</p>
        <p><strong>End:</strong> {{ selectedEvent?.end?.toLocaleString() }}</p>
      </q-card-section>

      <q-card-actions align="right">
        <q-btn flat label="Close" v-close-popup />
      </q-card-actions>
    </q-card>
    </q-dialog>
  </q-page>
</template>

<script setup>
  import { ref, onMounted } from "vue";
  import FullCalendar from '@fullcalendar/vue3';
  import themePlugin from "@fullcalendar/vue3/themes/monarch";
  import dayGridPlugin from "@fullcalendar/vue3/daygrid";
  import interactionPlugin from "@fullcalendar/vue3/interaction";
  import '@fullcalendar/vue3/skeleton.css';
  import '@fullcalendar/vue3/themes/monarch/theme.css';
  import '@fullcalendar/vue3/themes/monarch/palettes/purple.css';
  const events = ref([]);
  const calendarRef = ref(null);
  const calendarOptions = {
    plugins: [themePlugin, dayGridPlugin, interactionPlugin],
    initialView: "dayGridMonth",
    headerToolbar: {
      left: "prev,next today",
      center: "title",
      right: "dayGridMonth,dayGridWeek,dayGridDay",
    },
    titleFormat: { year: "numeric", month: "long", day: "numeric" },
    events: events.value,
    eventClick: handleEventClick,
  };
  function convertTime(time) {
    const [timePart, modifier] = time.trim().split(' ');
    let [hours, minutes] = timePart.split(':').map(Number);
    if (modifier.toUpperCase() === 'PM' && hours !== 12) {
      hours += 12;
    } else if (modifier.toUpperCase() === 'AM' && hours === 12) {
      hours = 0;
    }
    return `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:00`;
  }
  const eventDialog = ref(false)
  const selectedEvent = ref(null)

  function handleEventClick(info) {
    selectedEvent.value = {
      title: info.event.title,
      start: info.event.start,
      end: info.event.end,
      description: info.event.extendedProps.description,
      group: info.event.extendedProps.group,
      location: info.event.extendedProps.location
    }

    eventDialog.value = true
  }
  async function loadCSV() {
    const response = await fetch("/data/events.csv");
    const csvData = await response.text();
    const rows = csvData.split("\n").slice(1);
    const calendar = calendarRef.value.getApi();
    rows.forEach((row) => {
      const [start, end, title, description, group, location] = row.split(",");
      const [startdate, starttime, startampm] = start.split(" ")
      const [startmonth, startday, startyear] = startdate.split('/');
      const formattedStart = `${startyear}-${startmonth.padStart(2, '0')}-${startday.padStart(2, '0')}T${convertTime(starttime + ' ' + startampm)}`;
      const [enddate, endtime, endampm] = end.split(" ")
      const [endmonth, endday, endyear] = enddate.split('/');
      const formattedEnd = `${endyear}-${endmonth.padStart(2, '0')}-${endday.padStart(2, '0')}T${convertTime(endtime + ' ' + endampm)}`;
      console.log(formattedStart, formattedEnd)
      calendar.addEvent({
        title: title,
        start: `${formattedStart}`,
        end: `${formattedEnd}`,
        extendedProps: {
          description: description,
          group: group,
          location: location,
        },
      });
    });
  }
  onMounted(() => {
    loadCSV();
  });
</script>
