<script setup>
import { computed } from 'vue'
import { news } from '../data/content.js'

const featured = computed(() => news.find((n) => n.latest) || news[0])
const rest = computed(() => news.filter((n) => n !== featured.value))
</script>

<template>
  <section id="news" class="section">
    <div class="container">
      <div v-reveal>
        <p class="section-eyebrow">Updates</p>
        <h2 class="section-title">Release <span class="grad">changelog</span></h2>
        <p class="section-lead">
          Subsets go public one at a time. This is what has shipped so far.
        </p>
      </div>

      <a
        class="feature glass"
        :href="featured.href"
        target="_blank"
        rel="noopener"
        v-reveal
      >
        <div class="feature-side">
          <span class="chip new"><span class="dot"></span> Latest</span>
          <span class="feature-date mono">{{ featured.date }}</span>
          <span class="chip">{{ featured.tag }}</span>
        </div>
        <div class="feature-body">
          <h3>{{ featured.title }}</h3>
          <p>{{ featured.body }}</p>
          <span class="news-cta">{{ featured.cta }} <span class="arr">→</span></span>
        </div>
      </a>

      <ol class="log">
        <li
          v-for="(n, i) in rest"
          :key="n.date + n.title"
          class="log-item"
          v-reveal
          :style="{ transitionDelay: i * 80 + 'ms' }"
        >
          <div class="log-date mono">{{ n.date }}</div>
          <div class="log-body">
            <div class="log-head">
              <h4>{{ n.title }}</h4>
              <span class="chip">{{ n.tag }}</span>
            </div>
            <p>{{ n.body }}</p>
            <a :href="n.href" target="_blank" rel="noopener" class="news-cta small">
              {{ n.cta }} <span class="arr">→</span>
            </a>
          </div>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
.feature {
  margin-top: 2.5rem;
  padding: 1.9rem;
  display: grid;
  grid-template-columns: minmax(150px, 0.24fr) 1fr;
  gap: 1.6rem;
  border-color: var(--border-strong);
  transition: transform 0.18s ease, border-color 0.18s ease, opacity 0.6s ease;
}
.feature:hover {
  transform: translateY(-4px);
  border-color: var(--accent);
}
.feature-side {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.6rem;
}
.feature-date {
  font-size: 1.05rem;
  font-weight: 800;
  color: var(--accent-2);
}
.chip.new {
  border-color: var(--accent);
  color: var(--text);
}
.chip.new .dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--grad);
  box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.18);
}
.feature-body h3 {
  font-size: 1.35rem;
  margin-bottom: 0.55rem;
}
.feature-body p {
  color: var(--text-soft);
  font-size: 0.97rem;
  margin-bottom: 1rem;
}

.news-cta {
  font-weight: 700;
  color: var(--accent-2);
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
}
.news-cta.small {
  font-size: 0.9rem;
}
.arr {
  transition: transform 0.18s ease;
}
.feature:hover .arr,
.news-cta:hover .arr {
  transform: translateX(4px);
}

.log {
  list-style: none;
  margin: 1.5rem 0 0;
  padding: 0;
}
.log-item {
  display: grid;
  grid-template-columns: minmax(150px, 0.24fr) 1fr;
  gap: 1.6rem;
  padding: 1.25rem 0;
  border-top: 1px solid var(--border);
  transition: opacity 0.6s ease, transform 0.6s cubic-bezier(0.2, 0.7, 0.2, 1);
}
.log-date {
  color: var(--accent-2);
  font-weight: 800;
  font-size: 0.95rem;
}
.log-head {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  flex-wrap: wrap;
  margin-bottom: 0.35rem;
}
.log-head h4 {
  font-size: 1.05rem;
}
.log-body p {
  color: var(--text-soft);
  font-size: 0.93rem;
  margin-bottom: 0.6rem;
}

@media (max-width: 800px) {
  .feature,
  .log-item {
    grid-template-columns: 1fr;
    gap: 0.8rem;
  }
  .feature-side {
    flex-direction: row;
    align-items: center;
    flex-wrap: wrap;
  }
}
</style>
