<script setup lang="ts">
import {
  THRESHOLD_METRICS,
  METRIC_LABELS,
  type ThresholdLine,
  type ThresholdOverrides,
} from '~~/shared/types/sentinel'
import { formatMetric, isScoreMetric } from '~~/shared/utils/format'
import { mergeThresholds } from '~~/shared/utils/thresholds'
import type { ClientSite, ClientPage } from '~/composables/useSentinel'

interface Proposal {
  id: string
  label: string
  path: string
  template: string
}
interface SitemapResult {
  origin: string
  urlCount: number
  pages: Proposal[]
  warnings: string[]
}

const { config, refresh, siteId } = useSentinel()
const LEVELS = ['warn', 'fail'] as const

const busy = ref(false)
const errors = reactive<Record<string, string>>({})
const drop = (o: object, k: string) => Reflect.deleteProperty(o, k)
// Dynamic URLs defeat Nitro's typed $fetch (TS "excessive stack depth"); use a plain string fetch.
const api = <T = unknown,>(url: string, opts?: Record<string, unknown>) =>
  ($fetch as unknown as (u: string, o?: unknown) => Promise<T>)(url, opts)

function isRunning(site: string) {
  return config.value?.activeRun?.siteId === site
}

async function call<T>(key: string, fn: () => Promise<T>): Promise<T | undefined> {
  busy.value = true
  drop(errors, key)
  try {
    const r = await fn()
    await refresh()
    return r
  } catch (e) {
    const err = e as { data?: { statusMessage?: string }; message?: string }
    errors[key] = err.data?.statusMessage ?? err.message ?? 'Request failed'
  } finally {
    busy.value = false
  }
}

/* ---------- pages ---------- */
type LineForm = Record<(typeof LEVELS)[number], number | null>
type PageForm = { label: string; path: string; thresholds: Record<string, LineForm> }
const pageEdit = reactive<Record<string, PageForm>>({}) // key: site/page
const newPage = reactive<Record<string, { label: string; path: string }>>({})
const confirmPage = reactive<Record<string, boolean>>({})
const confirmSite = reactive<Record<string, boolean>>({})
const deleteHistory = reactive<Record<string, boolean>>({})

/** Lines a page inherits when it has no override of its own (global + site). */
function siteLines(site: ClientSite) {
  return mergeThresholds(config.value!.thresholds, site.thresholds)
}
function startPageEdit(site: ClientSite, p: ClientPage) {
  const thresholds = linesForm(pageOverrides(site, p))
  pageEdit[`${site.id}/${p.id}`] = { label: p.label, path: p.path, thresholds }
}
/** Per-page overrides = effective lines that differ from the site's. */
function pageOverrides(site: ClientSite, p: ClientPage): ThresholdOverrides {
  const base = siteLines(site)
  const out: ThresholdOverrides = {}
  for (const m of THRESHOLD_METRICS)
    for (const level of LEVELS)
      if (p.thresholds[m][level] !== base[m][level])
        out[m] = { ...out[m], [level]: p.thresholds[m][level] }
  return out
}
/** "90 / 50", "2.50 s / 4.00 s": the warn line, then the fail line. */
function formatLine(m: string, line: ThresholdLine) {
  return `${formatMetric(m, line.warn)} / ${formatMetric(m, line.fail)}`
}
/** Form inputs for a set of overrides: one `{ warn, fail }` per metric, `null` = inherit. */
function linesForm(overrides: ThresholdOverrides = {}) {
  const thresholds: Record<string, LineForm> = {}
  for (const m of THRESHOLD_METRICS)
    thresholds[m] = { warn: overrides[m]?.warn ?? null, fail: overrides[m]?.fail ?? null }
  return thresholds
}
/** Back from the form: only the filled-in values are kept as overrides. */
function formOverrides(form: Record<string, LineForm>): ThresholdOverrides {
  const thresholds: ThresholdOverrides = {}
  for (const m of THRESHOLD_METRICS)
    for (const level of LEVELS) {
      const v = form[m]![level]
      if (v != null && v !== ('' as unknown)) thresholds[m] = { ...thresholds[m], [level]: v }
    }
  return thresholds
}
async function savePage(site: ClientSite, p: ClientPage) {
  const key = `${site.id}/${p.id}`
  const f = pageEdit[key]!
  const r = await call(key, () =>
    api(`/api/sites/${site.id}/pages/${p.id}`, {
      method: 'PATCH',
      body: { label: f.label, path: f.path, thresholds: formOverrides(f.thresholds) },
    })
  )
  if (r) drop(pageEdit, key)
}
async function addPage(site: ClientSite) {
  const f = newPage[site.id] ?? { label: '', path: '' }
  const r = await call(site.id, () =>
    api(`/api/sites/${site.id}/pages`, {
      method: 'POST',
      body: { label: f.label, path: f.path },
    })
  )
  if (r) newPage[site.id] = { label: '', path: '' }
}
async function removePage(site: ClientSite, p: ClientPage) {
  const key = `${site.id}/${p.id}`
  const r = await call(key, () =>
    api(`/api/sites/${site.id}/pages/${p.id}`, {
      method: 'DELETE',
      query: { deleteRuns: deleteHistory[key] ? 1 : 0 },
    })
  )
  if (r) {
    drop(confirmPage, key)
    drop(deleteHistory, key)
  }
}

/* ---------- sites ---------- */
type SiteForm = { name: string; baseUrl: string; thresholds: Record<string, LineForm> }
const siteEdit = reactive<Record<string, SiteForm>>({})
const newSite = reactive({ name: '', baseUrl: '', fromSitemap: true })

/** Site overrides are stored as such (`site.thresholds`), unlike pages whose lines come merged. */
function startSiteEdit(site: ClientSite) {
  siteEdit[site.id] = {
    name: site.name,
    baseUrl: site.baseUrl,
    thresholds: linesForm(site.thresholds),
  }
}
const hasSiteOverrides = (site: ClientSite) => Object.keys(site.thresholds ?? {}).length > 0
async function saveSite(site: ClientSite) {
  const f = siteEdit[site.id]!
  const r = await call(site.id, () =>
    api(`/api/sites/${site.id}`, {
      method: 'PATCH',
      body: { name: f.name, baseUrl: f.baseUrl, thresholds: formOverrides(f.thresholds) },
    })
  )
  if (r) drop(siteEdit, site.id)
}
async function removeSite(site: ClientSite) {
  const r = await call(site.id, () =>
    api(`/api/sites/${site.id}`, {
      method: 'DELETE',
      query: { deleteRuns: deleteHistory[site.id] ? 1 : 0 },
    })
  )
  if (r) {
    drop(confirmSite, site.id)
    if (siteId.value === site.id) siteId.value = config.value?.sites[0]?.id ?? ''
  }
}
async function addSite() {
  const created = await call('new-site', () =>
    api<ClientSite>('/api/sites', {
      method: 'POST',
      body: { name: newSite.name, baseUrl: newSite.baseUrl },
    })
  )
  if (!created) return
  const url = newSite.baseUrl
  newSite.name = ''
  newSite.baseUrl = ''
  if (newSite.fromSitemap) await openImport(created.id, url)
}

/* ---------- sitemap import ---------- */
const importing = reactive<Record<string, { loading: boolean; result: SitemapResult | null }>>({})
const selected = reactive<Record<string, Set<string>>>({})

async function openImport(site: string, url: string) {
  importing[site] = { loading: true, result: null }
  const result = await call(site, () =>
    api<SitemapResult>('/api/sitemap', { method: 'POST', body: { url } })
  )
  if (!result) {
    drop(importing, site)
    return
  }
  const existing = new Set(config.value?.sites.find((s) => s.id === site)?.pages.map((p) => p.path))
  importing[site] = { loading: false, result }
  selected[site] = new Set(result.pages.filter((p) => !existing.has(p.path)).map((p) => p.path))
}
function toggleProposal(site: string, path: string) {
  const set = selected[site]!
  if (set.has(path)) set.delete(path)
  else set.add(path)
}
async function addSelected(site: ClientSite) {
  const result = importing[site.id]?.result
  if (!result) return
  const pages = result.pages
    .filter((p) => selected[site.id]?.has(p.path))
    .map(({ id, label, path }) => ({ id, label, path }))
  if (!pages.length) return
  const r = await call(site.id, () =>
    api(`/api/sites/${site.id}/pages`, { method: 'POST', body: { pages } })
  )
  if (r) drop(importing, site.id)
}
function alreadyHas(site: ClientSite, path: string) {
  return site.pages.some((p) => p.path === path)
}
</script>

<template>
  <div v-if="config">
    <section class="card">
      <h1>Settings</h1>
      <p class="muted small">
        Sites and pages are stored in <code>{{ config.sitesFile }}</code> and can be edited below
        (changes apply to the next run). Default thresholds and PSI options come from
        <code>sentinel.config.ts</code>.
      </p>
      <p v-if="config.sitesError" class="small" style="color: var(--poor)">
        ⚠ {{ config.sitesError }}
      </p>
      <table>
        <tbody>
          <tr>
            <th>Devices</th>
            <td>{{ config.strategies.join(', ') }}</td>
          </tr>
          <tr>
            <th>PSI samples</th>
            <td>
              {{ config.psi.samples }} per page × device, {{ config.psi.delayMs }} ms apart (samples
              after the first use a cache-busting URL parameter); a sample that fails on the network
              is retried {{ config.psi.retries }}× after {{ config.psi.retryDelayMs }} ms
            </td>
          </tr>
          <tr>
            <th>Browser checks</th>
            <td>
              <template v-if="config.crawl.enabled">
                Playwright on {{ config.strategies.join(' and ') }}: HTTP status, JavaScript errors,
                broken links (up to {{ config.crawl.maxLinks }} per page), meta tags, JSON-LD,
                accessibility audit (axe-core)
              </template>
              <span v-else class="pill">disabled</span>
            </td>
          </tr>
          <tr>
            <th>PSI API key</th>
            <td>
              <span v-if="config.hasApiKey" class="pill completed">configured</span>
              <span v-else class="pill fail">missing — set NUXT_PSI_API_KEY in .env</span>
            </td>
          </tr>
          <tr>
            <th>Release trigger</th>
            <td>
              <code>POST /api/runs</code> with
              <code
                >{ "siteId": "{{ config.sites[0]?.id ?? 'my-site' }}", "trigger": "release",
                "releaseTag": "v1.2.3" }</code
              >
            </td>
          </tr>
        </tbody>
      </table>
    </section>

    <section v-for="s in config.sites" :key="s.id" class="card">
      <div class="card-header">
        <div>
          <template v-if="!siteEdit[s.id]">
            <h2 style="margin: 0">
              {{ s.name }} <code class="muted small">{{ s.id }}</code>
              <span
                v-if="hasSiteOverrides(s)"
                class="pill"
                style="margin-left: 0.4em; font-weight: normal"
                title="This site has its own thresholds (its pages inherit them)"
                >custom thresholds</span
              >
            </h2>
            <div class="muted small">
              <a :href="s.baseUrl" target="_blank" rel="noopener">{{ s.baseUrl }}</a>
              · {{ s.pages.length }} pages
            </div>
          </template>
          <div v-else>
            <div class="row">
              <input v-model="siteEdit[s.id]!.name" placeholder="Name" style="width: 200px" />
              <input
                v-model="siteEdit[s.id]!.baseUrl"
                placeholder="https://www.example.com"
                style="width: 320px"
              />
              <button class="primary" :disabled="busy" @click="saveSite(s)">Save</button>
              <button :disabled="busy" @click="drop(siteEdit, s.id)">Cancel</button>
            </div>
            <div class="row site-thresholds">
              <span class="muted small"
                >Thresholds for all pages of this site (warn / fail, empty = default):</span
              >
              <label v-for="m in THRESHOLD_METRICS" :key="m" class="small">
                {{ METRIC_LABELS[m] }} {{ isScoreMetric(m) ? '<' : '>' }}
                <input
                  v-for="level in LEVELS"
                  :key="level"
                  v-model.number="siteEdit[s.id]!.thresholds[m]![level]"
                  type="number"
                  :step="m === 'cls' ? 0.01 : 1"
                  min="0"
                  :placeholder="String(config.thresholds[m][level])"
                  class="threshold-input"
                  :title="`${METRIC_LABELS[m]} ${level} line${m === 'cls' ? '' : isScoreMetric(m) ? ' (score)' : ' (ms)'} — leave empty to use the default (${formatMetric(m, config.thresholds[m][level])})`"
                />
              </label>
            </div>
          </div>
        </div>
        <div class="row">
          <span
            v-if="isRunning(s.id)"
            class="pill running"
            title="Editing is disabled while a run of this site is in progress"
            >run in progress</span
          >
          <button
            :disabled="busy || isRunning(s.id)"
            title="Edit name, URL and the thresholds of all its pages"
            @click="startSiteEdit(s)"
          >
            Edit site
          </button>
          <button :disabled="busy || isRunning(s.id)" @click="openImport(s.id, s.baseUrl)">
            Import from sitemap
          </button>
          <button
            class="danger"
            :disabled="busy || isRunning(s.id)"
            @click="confirmSite[s.id] = true"
          >
            Remove site
          </button>
        </div>
      </div>
      <p v-if="errors[s.id]" class="small" style="color: var(--poor)">⚠ {{ errors[s.id] }}</p>

      <div v-if="confirmSite[s.id]" class="confirm row">
        <span
          >Remove <strong>{{ s.name }}</strong> and its {{ s.pages.length }} pages from the
          configuration?</span
        >
        <label class="small"
          ><input v-model="deleteHistory[s.id]" type="checkbox" /> also delete its runs and
          results</label
        >
        <button class="danger" :disabled="busy" @click="removeSite(s)">Remove</button>
        <button :disabled="busy" @click="drop(confirmSite, s.id)">Cancel</button>
      </div>

      <div v-if="importing[s.id]" class="confirm">
        <div v-if="importing[s.id]!.loading" class="muted">
          Reading the sitemap of {{ s.baseUrl }}…
        </div>
        <template v-else-if="importing[s.id]!.result">
          <div class="row" style="justify-content: space-between">
            <strong>
              {{ importing[s.id]!.result!.urlCount }} URLs in the sitemap →
              {{ importing[s.id]!.result!.pages.length }} kinds of page. Tick the ones to monitor.
            </strong>
            <div class="row">
              <span class="muted small">{{ selected[s.id]?.size ?? 0 }} selected</span>
              <button
                class="primary"
                :disabled="busy || !selected[s.id]?.size"
                @click="addSelected(s)"
              >
                Add selected
              </button>
              <button :disabled="busy" @click="drop(importing, s.id)">Close</button>
            </div>
          </div>
          <p v-if="!importing[s.id]!.result!.pages.length" class="muted small">
            No sitemap found. Add pages by hand below.
          </p>
          <table v-else class="small" style="margin-top: 0.5rem">
            <thead>
              <tr>
                <th />
                <th>Kind of page</th>
                <th>Example URL</th>
                <th>Label</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="p in importing[s.id]!.result!.pages" :key="p.path">
                <td>
                  <input
                    type="checkbox"
                    :checked="selected[s.id]?.has(p.path)"
                    :disabled="alreadyHas(s, p.path)"
                    @change="toggleProposal(s.id, p.path)"
                  />
                </td>
                <td>
                  <code>{{ p.template }}</code>
                </td>
                <td>
                  <a :href="s.baseUrl + p.path" target="_blank" rel="noopener">{{ p.path }}</a>
                  <span v-if="alreadyHas(s, p.path)" class="pill" style="margin-left: 0.4em"
                    >already monitored</span
                  >
                </td>
                <td>{{ p.label }}</td>
              </tr>
            </tbody>
          </table>
          <p class="muted small" style="margin: 0.4rem 0 0">
            Each page adds about 75 s to a run. Pages that need a login or redirect elsewhere are
            measured as what PSI sees (often the login page) — leave them out.
          </p>
        </template>
      </div>

      <table>
        <thead>
          <tr>
            <th>Page</th>
            <th
              v-for="m in THRESHOLD_METRICS"
              :key="m"
              class="num"
              :title="
                isScoreMetric(m)
                  ? 'warn below the first value, fail below the second'
                  : 'warn above the first value, fail above the second'
              "
            >
              {{ METRIC_LABELS[m] }} {{ isScoreMetric(m) ? '<' : '>' }}
              <div class="muted small" style="font-weight: normal">warn / fail</div>
            </th>
            <th />
          </tr>
        </thead>
        <tbody>
          <template v-for="p in s.pages" :key="p.id">
            <tr v-if="!pageEdit[`${s.id}/${p.id}`]">
              <td>
                <strong>{{ p.label }}</strong>
                <span
                  v-if="Object.keys(pageOverrides(s, p)).length"
                  class="pill"
                  style="margin-left: 0.4em"
                  title="This page has its own thresholds"
                  >custom</span
                >
                <div class="muted small" :title="p.url">{{ p.path }}</div>
              </td>
              <td v-for="m in THRESHOLD_METRICS" :key="m" class="num" style="white-space: nowrap">
                {{ formatLine(m, p.thresholds[m]) }}
              </td>
              <td class="num" style="white-space: nowrap">
                <template v-if="confirmPage[`${s.id}/${p.id}`]">
                  <label class="small"
                    ><input v-model="deleteHistory[`${s.id}/${p.id}`]" type="checkbox" /> delete
                    history</label
                  >
                  <button class="danger small" :disabled="busy" @click="removePage(s, p)">
                    Remove
                  </button>
                  <button
                    class="small"
                    :disabled="busy"
                    @click="drop(confirmPage, `${s.id}/${p.id}`)"
                  >
                    Cancel
                  </button>
                </template>
                <template v-else>
                  <button
                    class="small"
                    :disabled="busy || isRunning(s.id)"
                    title="Edit label, path and thresholds"
                    @click="startPageEdit(s, p)"
                  >
                    Edit
                  </button>
                  <button
                    class="small danger"
                    :disabled="busy || isRunning(s.id)"
                    @click="confirmPage[`${s.id}/${p.id}`] = true"
                  >
                    Remove
                  </button>
                </template>
              </td>
            </tr>
            <tr v-else class="editing">
              <td class="edit-page">
                <input v-model="pageEdit[`${s.id}/${p.id}`]!.label" placeholder="Label" />
                <input v-model="pageEdit[`${s.id}/${p.id}`]!.path" placeholder="/path" />
                <div class="muted small" style="margin-top: 0.3rem">
                  id <code>{{ p.id }}</code> (history key, unchanged)
                </div>
              </td>
              <td v-for="m in THRESHOLD_METRICS" :key="m" class="num" style="white-space: nowrap">
                <input
                  v-for="level in LEVELS"
                  :key="level"
                  v-model.number="pageEdit[`${s.id}/${p.id}`]!.thresholds[m]![level]"
                  type="number"
                  :step="m === 'cls' ? 0.01 : 1"
                  min="0"
                  :placeholder="String(siteLines(s)[m][level])"
                  class="threshold-input"
                  :title="`${METRIC_LABELS[m]} ${level} line${m === 'cls' ? '' : isScoreMetric(m) ? ' (score)' : ' (ms)'} — leave empty to use the default (${formatMetric(m, siteLines(s)[m][level])})`"
                />
              </td>
              <td class="num" style="white-space: nowrap">
                <button class="primary small" :disabled="busy" @click="savePage(s, p)">Save</button>
                <button class="small" :disabled="busy" @click="drop(pageEdit, `${s.id}/${p.id}`)">
                  Cancel
                </button>
              </td>
            </tr>
            <tr v-if="errors[`${s.id}/${p.id}`]">
              <td
                :colspan="THRESHOLD_METRICS.length + 2"
                class="small"
                style="color: var(--poor); white-space: normal"
              >
                ⚠ {{ errors[`${s.id}/${p.id}`] }}
              </td>
            </tr>
          </template>
          <tr class="add-row">
            <td :colspan="THRESHOLD_METRICS.length + 2">
              <div class="row">
                <span class="muted small">Add a page:</span>
                <input
                  :value="newPage[s.id]?.label ?? ''"
                  placeholder="Label (optional)"
                  style="width: 200px"
                  :disabled="isRunning(s.id)"
                  @input="
                    newPage[s.id] = {
                      label: ($event.target as HTMLInputElement).value,
                      path: newPage[s.id]?.path ?? '',
                    }
                  "
                />
                <input
                  :value="newPage[s.id]?.path ?? ''"
                  placeholder="/path/of/the/page"
                  style="width: 320px"
                  :disabled="isRunning(s.id)"
                  @input="
                    newPage[s.id] = {
                      label: newPage[s.id]?.label ?? '',
                      path: ($event.target as HTMLInputElement).value,
                    }
                  "
                  @keyup.enter="addPage(s)"
                />
                <button
                  class="primary"
                  :disabled="busy || isRunning(s.id) || !newPage[s.id]?.path"
                  @click="addPage(s)"
                >
                  Add
                </button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
      <p class="muted small" style="margin: 0.4rem 0 0">
        Threshold lines (warn / fail), from Google's colour bands: scores alert when below a line,
        timings when above it. Defaults come from <code>sentinel.config.ts</code>; the lines of a
        whole site are set with "Edit site", a page's own lines with Edit (empty = inherit).
      </p>
    </section>

    <section class="card">
      <h2>Add a site</h2>
      <div class="row">
        <input
          v-model="newSite.baseUrl"
          placeholder="https://www.example.com"
          style="width: 320px"
          @keyup.enter="addSite"
        />
        <input
          v-model="newSite.name"
          placeholder="Name (optional)"
          style="width: 200px"
          @keyup.enter="addSite"
        />
        <label class="small"
          ><input v-model="newSite.fromSitemap" type="checkbox" /> then propose pages from its
          sitemap</label
        >
        <button class="primary" :disabled="busy || !newSite.baseUrl" @click="addSite">
          Add site
        </button>
      </div>
      <p v-if="errors['new-site']" class="small" style="color: var(--poor)">
        ⚠ {{ errors['new-site'] }}
      </p>
      <p class="muted small" style="margin: 0.5rem 0 0">
        Same as <code>pnpm sentinel:init &lt;url&gt;</code>. Each site has its own pages, history
        and selector entry in the top bar.
      </p>
    </section>
  </div>
</template>
