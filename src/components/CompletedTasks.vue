<script setup>
import { computed, ref } from "vue";
import { useI18n } from "vue-i18n";

const { t } = useI18n();

const pageSize = 6;
const currentPage = ref(0);

const items = [
  {
    to: "/valinge",
    src: "/images/valinge/valinge.webp",
    alt: "Lilla Lunden",
    label: "Lilla Lunden",
  },
  {
    to: "/borgvattnet",
    src: "/images/borgvattnet/Borgvattnet.webp",
    alt: "Borgvattnet",
    label: "borgvattnet",
  },
  {
    to: "/brahehus",
    src: "/images/brahehus/Brahehus.webp",
    alt: "Brahehus",
    label: "brahehus",
  },
  {
    to: "/barnmordarkorset",
    src: "/images/barnmordarkorset/Barnmordarkorset.webp",
    alt: "Barnmördarkorset",
    label: "barnmordarkorset",
  },
  {
    to: "/askhults-by",
    src: "/images/askhults_by/askhult.webp",
    alt: "Äskhults By",
    label: "askhultsby",
  },
  {
    to: "/annas-bed-and-kitchen",
    src: "/images/annas_bed_and_kitchen/annas_bed_and_kitchen.webp",
    alt: "Annas Bed & Kitchen",
    label: "annasbedandkitchen",
  },
  {
    to: "/sonjas-veranda",
    src: "/images/sonjas_veranda/sonjas_veranda.webp",
    alt: "Sonjas Veranda",
    label: "sonjasveranda",
  },
  {
    to: "/jugend-house",
    src: "/images/jugend_house/klevs_gastgiveri.webp",
    alt: "Klevs gästgiveri",
    label: "jugendhouse",
  },
  {
    to: "/rydals-herrgard",
    src: "/images/rydals_herrgard/rydals_herrgard.webp",
    alt: "Rydals Herrgård",
    label: "rydals",
  },
  {
    to: "/rankhyttan",
    src: "/images/rankhyttan/rankhyttan.webp",
    alt: "Rankhyttans Herrgård",
    label: "rankhyttan",
  },
  {
    to: "/gathenhielmska-huset",
    src: "/images/gathenhielmska_huset/Gathenhielmska_huset.webp",
    alt: "Gathenhielmska Huset",
    label: "gathenhielmska",
  },
  {
    to: "/hemsokta-museet",
    src: "/images/hemsokta_museet/Hemsokta_museet.webp",
    alt: "Hemsökta museet",
    label: "hemsokta",
  },
  {
    to: "/hjortsberga",
    src: "/images/hjortsberga/Hjortsberga.webp",
    alt: "Hjortsberga Prästgård",
    label: "hjortsberga",
  },
  {
    to: "/frammegarden",
    src: "/images/Frammegarden/Frammegarden.webp",
    alt: "Frammegården",
    label: "frammegarden",
  },
];

const totalPages = computed(() => Math.ceil(items.length / pageSize));

const pagedItems = computed(() => {
  const start = currentPage.value * pageSize;
  return items.slice(start, start + pageSize);
});

function goToPage(index) {
  currentPage.value = index;
}

function goPrevious() {
  currentPage.value =
    currentPage.value === 0 ? totalPages.value - 1 : currentPage.value - 1;
}

function goNext() {
  currentPage.value =
    currentPage.value === totalPages.value - 1 ? 0 : currentPage.value + 1;
}
</script>

<template>
  <section id="investigations" class="section-shell investigations-section">
    <div class="section-heading">
      <p class="section-kicker">{{ t("investigations_heading") }}</p>
      <h2>{{ t("investigations_heading") }}</h2>
      <p>
        {{ t("investigations_subheading") }}. {{ t("learn_subheading2") }}
        <router-link to="/map-view" class="map-link">
          {{ t("learn_subheading3") }}
        </router-link>
      </p>
    </div>

    <div class="featured-grid investigations-grid">
      <router-link
        v-for="item in pagedItems"
        :key="item.to"
        :to="item.to"
        class="featured-card"
      >
        <img :src="item.src" :alt="item.alt" loading="lazy" />
        <div class="featured-overlay"></div>
        <div class="featured-copy">
          <h3>{{ t(item.label) }}</h3>
          <span class="featured-link">{{ t("investigations_link") }}</span>
        </div>
      </router-link>
    </div>

    <div v-if="totalPages > 1" class="carousel-controls">
      <button type="button" class="carousel-button" @click="goPrevious">
        {{ t("investigations_previous") }}
      </button>

      <div class="carousel-dots" aria-label="Investigation pages">
        <button
          v-for="page in totalPages"
          :key="page"
          type="button"
          class="carousel-dot"
          :class="{ 'carousel-dot-active': currentPage === page - 1 }"
          @click="goToPage(page - 1)"
        >
          <span class="sr-only">{{ t("investigations_page") }} {{ page }}</span>
        </button>
      </div>

      <button type="button" class="carousel-button" @click="goNext">
        {{ t("investigations_next") }}
      </button>
    </div>
  </section>
</template>

<style scoped>
.investigations-section {
  margin-top: 4rem;
}

.section-shell {
  width: min(1200px, calc(100% - 2rem));
  margin-inline: auto;
}

.section-heading {
  margin-bottom: 2.5rem;
}

.section-kicker {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  margin: 0 0 1rem;
  font-size: 1rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #d8c39c;
}

.section-kicker::before {
  content: "";
  width: 2.5rem;
  height: 1px;
  background: currentColor;
}

.section-heading h2,
.section-heading p {
  text-align: left;
}

.section-heading h2 {
  justify-content: flex-start;
}

.section-heading p {
  padding-top: 0;
}

.map-link {
  color: #d8c39c;
}

.investigations-grid {
  display: grid;
  gap: 0.85rem;
}

.featured-card {
  position: relative;
  min-height: 250px;
  border-radius: 22px;
  overflow: hidden;
  text-decoration: none;
  color: inherit;
}

.featured-card img,
.featured-overlay {
  position: absolute;
  inset: 0;
}

.featured-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.featured-card:hover img {
  transform: scale(1.05);
}

.featured-overlay {
  background:
    linear-gradient(180deg, rgba(0, 0, 0, 0.08), rgba(0, 0, 0, 0.85)),
    linear-gradient(0deg, rgba(10, 12, 14, 0.9), transparent 35%);
}

.featured-copy {
  position: absolute;
  z-index: 1;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  left: 0;
  right: 0;
  bottom: 1.5rem;
  padding: 0 1.1rem;
}

.featured-copy h3 {
  text-align: left;
  padding: 0;
  margin-top: 0;
  font-size: 1.25rem;
  line-height: 1.05;
}

.featured-link {
  display: inline-flex;
  margin-top: 0.7rem;
  font-family: var(--font-display);
  color: #d8c39c;
  font-size: 1rem;
  align-self: flex-start;
}

.carousel-controls {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-top: 1rem;
}

.carousel-button {
  border: 1px solid rgba(216, 195, 156, 0.35);
  background: rgba(255, 255, 255, 0.04);
  color: #f8f2e8;
  border-radius: 999px;
  padding: 0.85rem 1.2rem;
  font-family: var(--font-display);
  cursor: pointer;
  transition:
    transform 0.2s ease,
    background-color 0.2s ease,
    border-color 0.2s ease;
}

.carousel-button:hover {
  transform: translateY(-1px);
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(216, 195, 156, 0.65);
}

.carousel-dots {
  display: flex;
  align-items: center;
  gap: 0.65rem;
}

.carousel-dot {
  width: 0.85rem;
  height: 0.85rem;
  border-radius: 999px;
  border: 0;
  background: rgba(255, 255, 255, 0.18);
  cursor: pointer;
}

.carousel-dot-active {
  background: #d8c39c;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

@media (min-width: 900px) {
  .investigations-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .investigations-section {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
}

@media (max-width: 767px) {
  .featured-card {
    min-height: 220px;
  }

  .carousel-controls {
    justify-content: center;
    gap: 0.75rem;
    margin-top: 1.25rem;
  }

  .carousel-button {
    width: 2.75rem;
    min-width: 2.75rem;
    height: 2.75rem;
    padding: 0;
    border-radius: 8px;
    font-size: 0;
  }

  .carousel-button::before {
    font-size: 1.5rem;
    line-height: 1;
  }

  .carousel-button:first-child::before {
    content: "‹";
  }

  .carousel-button:last-child::before {
    content: "›";
  }

  .carousel-dots {
    min-height: 2.75rem;
    padding: 0 0.35rem;
  }

  .carousel-dot {
    width: 0.7rem;
    height: 0.7rem;
  }
}
</style>
