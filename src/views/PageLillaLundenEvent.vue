<script setup>
import { useHead } from "@vueuse/head";
import { computed } from "vue";
import { useI18n } from "vue-i18n";

import PlaceHeader from "../components/PlaceHeader.vue";
import PlaceHistory from "../components/PlaceHistory.vue";
import PlaceReadMore from "../components/PlaceReadMore.vue";

import lillaLundenEvent_sv from "../Locales/sv/LillaLundenEvent.json";
import lillaLundenEvent_en from "../Locales/en/LillaLundenEvent.json";

const { locale } = useI18n();

const lillaLundenEvent = computed(() => {
  return locale.value === "sv"
    ? lillaLundenEvent_sv
    : lillaLundenEvent_en;
});

// Begränsa description till 155 tecken
const seoDescription = lillaLundenEvent.value.history[0].text[0].slice(0, 155);

// Head + JSON-LD schema
useHead({
  title: `${lillaLundenEvent.value.title} – Historiska Röster`,
  meta: [
    { name: "description", content: seoDescription },
    {
      name: "keywords",
      content:
        "Rydals Herrgård, Spökjakt, event, hemsökt herrgård, paranormalt, Historiska Röster",
    },
  ],
  link: [
    {
      rel: "canonical",
      href: "https://www.historiskaroster.se/lilla-lunden-event",
    },
  ],
  script: [
    {
      type: "application/ld+json",
      children: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "Event",
        "name": lillaLundenEvent.value.title,
        "description": lillaLundenEvent.value.history[0].text[0],
        "image":
          "https://www.historiskaroster.se" + lillaLundenEvent.value.image,
        "startDate": lillaLundenEvent.value.eventDate || "Okänt datum",
        "endDate": lillaLundenEvent.value.eventEndDate || undefined,
        "location": {
          "@type": "Place",
          "name": "Lilla Lunden",
          "address": {
            "@type": "PostalAddress",
            "addressLocality": "Lilla Lunden",
            "addressCountry": "SE",
          },
        },
        "eventStatus": "https://schema.org/EventScheduled",
        "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
        "url": "https://www.historiskaroster.se/lilla-lunden-event",
      }),
    },
  ],
});
</script>

<template>
  <div v-if="lillaLundenEvent">
    <PlaceHeader
      :title="lillaLundenEvent.title"
      :investigation="lillaLundenEvent.investigation"
      :date="lillaLundenEvent.investigationDate"
      :image="lillaLundenEvent.image"
    />
    <PlaceHistory 
      :content="lillaLundenEvent.history" 
    />
    <PlaceReadMore
      :moreTitle="lillaLundenEvent.moreTitle"
      :more="lillaLundenEvent.more"
    />
  </div>
  <div v-else>
    <p>Laddar platsinformation...</p>
  </div>
</template>
