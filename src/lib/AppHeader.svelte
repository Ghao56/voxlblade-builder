<script lang="ts">
  import { createEventDispatcher, onMount, onDestroy } from 'svelte'
  import BuildSaves from '../BuildSaves.svelte'

  export let activeAppTab: 'overview' | 'analyze' = 'overview'

  const dispatch = createEventDispatcher<{ switchTab: 'overview' | 'analyze' }>()

  let cleanupKeydown: (() => void) | undefined
  onMount(() => {
    function handleKeydown(e: KeyboardEvent) {
      if (e.key === 'Tab' && !e.ctrlKey && !e.altKey && !e.metaKey) {
        const tag = (e.target as HTMLElement)?.tagName?.toLowerCase()
        if (tag === 'input' || tag === 'textarea' || tag === 'select') return
        e.preventDefault()
        dispatch('switchTab', activeAppTab === 'overview' ? 'analyze' : 'overview')
      }
    }
    window.addEventListener('keydown', handleKeydown)
    cleanupKeydown = () => window.removeEventListener('keydown', handleKeydown)
  })
  onDestroy(() => { cleanupKeydown?.() })
</script>

<header>
  <div class="brand">
    <h1>Voxl<span class="accent">Builder</span></h1>
    <p class="header-hint">Click a cell to edit. Use the wand to enchant.</p>
  </div>
  <nav class="app-tabs" aria-label="Views">
    <button class="app-tab" class:app-tab--active={activeAppTab === 'overview'} aria-pressed={activeAppTab === 'overview'} on:click={() => dispatch('switchTab', 'overview')}>Overview</button>
    <button class="app-tab" class:app-tab--active={activeAppTab === 'analyze'} aria-pressed={activeAppTab === 'analyze'} on:click={() => dispatch('switchTab', 'analyze')}>Analyze</button>
  </nav>
</header>

<BuildSaves />

<style>
  header {
    position: sticky;
    top: 0;
    z-index: 60;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
    padding: 14px 18px;
    border-radius: var(--radius-xl);
    border: 1px solid var(--border);
    background: var(--surface);
    margin-bottom: 12px;
  }
  .brand {
    display: flex;
    flex-direction: column;
    gap: 2px;
    min-width: 0;
  }
  h1 {
    font-family: var(--font-display);
    font-size: 1.35rem;
    font-weight: 600;
    letter-spacing: -.01em;
    line-height: 1.2;
    margin: 0;
    color: var(--ink);
  }
  .accent {
    color: var(--accent);
  }
  .header-hint {
    margin: 0;
    font-size: .72rem;
    color: var(--ink-dim);
  }

  .app-tabs {
    display: flex;
    gap: 2px;
    padding: 3px;
    border-radius: var(--radius-md);
    background: var(--surface2);
    border: 1px solid var(--border);
    width: fit-content;
  }
  .app-tab {
    border: none;
    background: transparent;
    padding: 6px 16px;
    border-radius: var(--radius-sm);
    cursor: pointer;
    color: var(--ink-muted);
    font-family: var(--font-body);
    font-size: .78rem;
    font-weight: 500;
    transition: background-color var(--transition-fast), color var(--transition-fast);
  }
  .app-tab:hover { color: var(--ink); }
  .app-tab--active {
    background: var(--surface4);
    color: var(--accent);
    font-weight: 600;
  }
  .app-tab:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 1px;
  }

  @media (max-width: 640px) {
    header { align-items: flex-start; padding: 12px 14px; }
    .app-tab { padding: 7px 14px; min-height: 38px; }
  }
</style>
