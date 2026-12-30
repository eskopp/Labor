<script lang="ts">
  import AppletCard from '#lib/components/AppletCard.svelte';
  import Seo from '#lib/components/Seo.svelte';
  import { applets, appletsIn } from '../data/applets';
  import { categories } from '../data/categories';

  let activeFilter = $state<string | null>(null);
  const filtered = $derived(
    activeFilter ? applets.filter((a) => a.category === activeFilter) : applets,
  );
  const categoriesWithApplets = $derived(categories.filter((c) => appletsIn(c.id).length > 0));
</script>

<Seo
  title="Labor: interaktive Simulationen und Werkzeuge"
  description="Interaktive Simulationen, mathematische Visualisierungen, Lernapplets und Werkzeuge für den Browser."
/>

<div class="wrap" data-search-root>
  <section class="intro" aria-labelledby="titel">
    <h1 id="titel">Experimente</h1>
    <p>Interaktive Simulationen aus Physik, Chemie und Mathematik.</p>
  </section>

  <nav class="filter-bar" aria-label="Nach Fachgebiet filtern">
    <button
      class={['filter-pill', activeFilter === null && 'active']}
      onclick={() => (activeFilter = null)}
    >
      Alle
    </button>
    {#each categoriesWithApplets as category (category.id)}
      <button
        class={['filter-pill', activeFilter === category.id && 'active']}
        onclick={() => (activeFilter = activeFilter === category.id ? null : category.id)}
      >
        {category.title}
      </button>
    {/each}
  </nav>

  <section aria-labelledby="experimente">
    <h2 class="visually-hidden" id="experimente">Experimente</h2>
    <p class="search-state" role="status" data-search-state></p>
    {#if filtered.length > 0}
      <ul class="card-grid">
        {#each filtered as applet (applet.href)}
          <AppletCard {applet} />
        {/each}
      </ul>
    {:else}
      <p class="empty-state">Keine Experimente in dieser Kategorie.</p>
    {/if}
  </section>
</div>
