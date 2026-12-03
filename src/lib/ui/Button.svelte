<script lang="ts">
  import type { Snippet } from 'svelte'

  let {
    variant = 'default',
    size = 'md',
    active = false,
    disabled = false,
    onclick,
    children,
  }: {
    variant?: 'default' | 'positive' | 'negative' | 'warning' | 'info' | 'neutral'
    size?: 'sm' | 'md' | 'lg'
    active?: boolean
    disabled?: boolean
    onclick?: () => void
    children?: Snippet
  } = $props()
</script>

<button
  class="ui-btn"
  class:ui-btn--positive={variant === 'positive'}
  class:ui-btn--negative={variant === 'negative'}
  class:ui-btn--warning={variant === 'warning'}
  class:ui-btn--info={variant === 'info'}
  class:ui-btn--neutral={variant === 'neutral'}
  class:ui-btn--sm={size === 'sm'}
  class:ui-btn--lg={size === 'lg'}
  class:ui-btn--active={active}
  {disabled}
  onclick={() => onclick?.()}
>
  {#if children}{@render children()}{/if}
</button>

<style>
  .ui-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    padding: 5px 12px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--border);
    background: var(--surface2);
    color: var(--ink-muted);
    font-family: var(--font-body);
    font-size: .76rem;
    font-weight: 500;
    letter-spacing: 0;
    cursor: pointer;
    white-space: nowrap;
    transition: background-color var(--duration-fast) var(--ease-out), border-color var(--duration-fast) var(--ease-out), color var(--duration-fast) var(--ease-out), opacity var(--duration-fast) var(--ease-out);
  }
  .ui-btn:hover {
    background: var(--surface3);
    border-color: var(--border-hover);
    color: var(--ink);
  }
  .ui-btn:active {
    background: var(--surface4);
  }
  .ui-btn:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }
  .ui-btn:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }

  /* Sizes */
  .ui-btn--sm {
    padding: 2px 8px;
    font-size: var(--text-2xs);
  }
  .ui-btn--lg {
    padding: 8px 16px;
    font-size: var(--text-sm-plus);
  }

  /* Variants: semantic text only, chrome stays neutral */
  .ui-btn--positive { color: var(--accent); }
  .ui-btn--positive:hover { color: var(--accent); }
  .ui-btn--positive.ui-btn--active { color: var(--accent); border-color: var(--accent-dim); }

  .ui-btn--negative { color: var(--neg); }
  .ui-btn--negative:hover { color: var(--neg); }
  .ui-btn--negative.ui-btn--active { color: var(--neg); border-color: var(--neg-dim); }

  .ui-btn--warning { color: var(--accent2); }
  .ui-btn--warning:hover { color: var(--accent2); }
  .ui-btn--warning.ui-btn--active { color: var(--accent2); border-color: var(--accent2); }

  .ui-btn--info { color: var(--infusion); }
  .ui-btn--info:hover { color: var(--infusion); }
  .ui-btn--info.ui-btn--active { color: var(--infusion); border-color: var(--infusion-border); }

  .ui-btn--neutral {
    background: transparent;
    color: var(--ink-muted);
  }
  .ui-btn--neutral:hover {
    background: var(--surface3);
    color: var(--ink);
  }
</style>
