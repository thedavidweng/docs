<script setup lang="ts">
import { VPLink } from 'vitepress/theme-without-fonts'

const docs = [
  { path: '/money/docs/GETTING_STARTED', title: 'Getting started', desc: 'Install, setup, demo mode, and provider pricing.' },
  { path: '/money/docs/PRD', title: 'Product requirements', desc: 'Why money exists, what it commits to, and what it is not.' },
  { path: '/money/docs/ARCHITECTURE', title: 'Architecture', desc: 'Module boundaries, data flow, and contract design.' },
  { path: '/money/docs/SCHEMA', title: 'Database schema', desc: 'Canonical tables for institutions, items, accounts, transactions.' },
  { path: '/money/docs/CONFIG', title: 'Configuration', desc: 'Config loading, env files, secrets, and resolution rules.' },
  { path: '/money/docs/ROADMAP', title: 'Roadmap', desc: 'Phased development, current focus, and deferred work.' },
]
</script>

<template>
  <div>
    <h2 class="money-section-heading">Documentation</h2>
    <div class="money-docs-grid">
      <VPLink v-for="doc in docs" :key="doc.path" class="money-doc-card" :href="doc.path">
        <span class="money-doc-card-title">{{ doc.title }}</span>
        <span class="money-doc-card-desc">{{ doc.desc }}</span>
        <span class="money-doc-card-arrow">Open →</span>
      </VPLink>
    </div>
  </div>
</template>
