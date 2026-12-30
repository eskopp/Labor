<script lang="ts">
  import type { Snippet } from 'svelte';

  interface Canvas {
    id: string;
    title: string;
    label: string;
    tall?: boolean;
  }

  interface Props {
    /** Drawing areas shown above the readouts, in this order. */
    canvases: Canvas[];
    /** Hook name on the root element, `data-<hook>`. */
    hook: string;
    readouts?: boolean;
    stage?: Snippet;
    children: Snippet;
  }

  let { canvases, hook, readouts = true, stage, children }: Props = $props();
  let sheetOpen = $state(false);
  let proseExpanded = $state(false);
  let triggerEl: HTMLButtonElement | undefined = $state();
  let controlsEl: HTMLElement | undefined = $state();

  function openSheet() {
    sheetOpen = true;
    requestAnimationFrame(() => controlsEl?.querySelector<HTMLElement>('.controls-close')?.focus());
  }

  function closeSheet() {
    sheetOpen = false;
    triggerEl?.focus();
  }

  function onKeydown(e: KeyboardEvent) {
    if (e.key === 'Escape' && sheetOpen) {
      e.preventDefault();
      closeSheet();
    }
  }
</script>

<svelte:window onkeydown={onKeydown} />

<div class={['kit-app', sheetOpen && 'sheet-open']} {...{ [`data-${hook}`]: '' }}>
  <div class="applet-shell">
    <div class="stage">
      {#each canvases as canvas (canvas.id)}
        <section class="panel canvas-panel" aria-label={canvas.title}>
          <h2>{canvas.title}</h2>
          <canvas
            class={['kit-canvas', canvas.tall && 'kit-tall']}
            data-canvas={canvas.id}
            role="img"
            aria-label={canvas.label}
          ></canvas>
        </section>
      {/each}
      {@render stage?.()}
      {#if readouts}
        <section class="panel readouts-panel" aria-labelledby="{hook}-werte">
          <h2 id="{hook}-werte">Messwerte</h2>
          <div data-readouts></div>
        </section>
      {/if}
    </div>

    <aside class="panel controls" aria-labelledby="{hook}-regler" bind:this={controlsEl}>
      <div class="controls-header">
        <span class="mobile-sheet-handle"></span>
        <span class="controls-title" id="{hook}-regler">Einstellungen</span>
        <button
          class="controls-toggle"
          onclick={() => (sheetOpen = !sheetOpen)}
          aria-expanded={sheetOpen}
        >
          <span>Einstellungen</span>
        </button>
        <button class="controls-close" onclick={closeSheet} aria-label="Schließen">✕</button>
      </div>
      <div data-controls></div>
    </aside>
  </div>

  <button
    class="mobile-sheet-trigger"
    bind:this={triggerEl}
    onclick={openSheet}
    aria-expanded={sheetOpen}
    aria-controls="{hook}-regler"
  >
    <span class="mobile-sheet-handle"></span>
    <span>Einstellungen</span>
  </button>

  {#if sheetOpen}
    <button class="mobile-sheet-backdrop" onclick={closeSheet} aria-label="Schließen"></button>
  {/if}

  <button
    class="prose-toggle"
    onclick={() => (proseExpanded = !proseExpanded)}
    aria-expanded={proseExpanded}
    aria-controls="{hook}-erklaerung-body"
  >
    {proseExpanded ? 'Weniger' : 'Mehr anzeigen'}
  </button>
  <article
    id="{hook}-erklaerung-body"
    class={['prose', proseExpanded && 'expanded']}
    aria-labelledby="{hook}-erklaerung"
    role="region"
  >
    <h2 id="{hook}-erklaerung">Erklärung</h2>
    {@render children()}
  </article>
</div>
