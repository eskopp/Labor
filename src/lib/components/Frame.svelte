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
  let controlsCollapsed = $state(false);
</script>

<div class="kit-app" {...{ [`data-${hook}`]: '' }}>
  <div class="applet-shell">
    <div class="stage">
      {#each canvases as canvas (canvas.id)}
        <section class="panel" aria-label={canvas.title}>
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
        <section class="panel" aria-labelledby="{hook}-werte">
          <h2 id="{hook}-werte">Messwerte</h2>
          <div data-readouts></div>
        </section>
      {/if}
    </div>
    <aside
      class={['panel', 'controls', controlsCollapsed && 'collapsed']}
      aria-labelledby="{hook}-regler"
    >
      <button
        class="controls-toggle"
        onclick={() => (controlsCollapsed = !controlsCollapsed)}
        aria-expanded={!controlsCollapsed}
      >
        <span id="{hook}-regler">Einstellungen</span>
      </button>
      <div data-controls></div>
    </aside>
  </div>
  <article class="prose" aria-labelledby="{hook}-erklaerung">
    <h2 id="{hook}-erklaerung">Erklärung</h2>
    {@render children()}
  </article>
</div>
