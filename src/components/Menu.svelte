<script lang="ts">
  import { onMount } from 'svelte'
  import { PluginSideMenu } from '@duplicis/plugin-settings'
  import { i18n, type BankVaultMemoryPlugin } from '../plugin'
  import { freshness, sameName, withHistory, type PlotRange, type VaultKind } from '../memory'
  import History from './History.svelte'
  let { Plugin, plugin }: { Plugin: typeof BankVaultMemoryPlugin; plugin: BankVaultMemoryPlugin } =
    $props()
  let selected = $state('')
  let kind: VaultKind = $state('vault')
  let metric = $state('')
  let range: PlotRange = $state('week')
  let now = $state(Date.now())
  /** The character and storage awaiting confirmation; switching either cancels it. */
  let forgetting = $state('')
  const player = $derived(selected || plugin.view.current)
  const memory = $derived(plugin.view.memories[player])
  const vault = $derived(memory?.[kind])
  const history = $derived(
    vault?.history ?? (vault ? withHistory(undefined, vault).history : undefined) ?? {},
  )
  const categories = $derived(
    Object.entries(history).filter(([key]) => key.startsWith('category:')),
  )
  const series = $derived(history[metric])
  $effect(() => {
    if (!history[metric])
      metric =
        Object.keys(history).find((key) => key.startsWith('item:')) ?? Object.keys(history)[0] ?? ''
  })
  onMount(() => {
    const timer = setInterval(() => (now = Date.now()), 30000)
    return () => clearInterval(timer)
  })
  const delta = (value?: string) =>
    value === undefined ? '—' : BigInt(value) > 0n ? `+${value}` : value
</script>

<PluginSideMenu plugin={Plugin} title={i18n.t.ui.title()} settingsLabel={i18n.t.ui.settings()}>
  <div class="vault-memory text-base">
    <label
      >{i18n.t.ui.character()}
      <select class="select" bind:value={selected}>
        <option value=""
          >{i18n.t.ui.current()}{plugin.view.current ? ` (${plugin.view.current})` : ''}</option
        >
        {#each plugin.view.characters as character}<option value={character}>{character}</option
          >{/each}
      </select>
    </label>
    <label
      >{i18n.t.ui.storage()}
      <select class="select" bind:value={kind}
        ><option value="vault">{i18n.t.ui.private()}</option><option value="gvault"
          >{i18n.t.ui.guild()}</option
        ></select
      >
    </label>
    {#if memory?.bank}
      <p title={new Date(memory.bank.lastUpdate).toLocaleString()}>
        {i18n.t.ui.bank()}: {memory.bank.gold}
        {i18n.t.ui.gold()} · {i18n.t.ui.observed()}
        {freshness(memory.bank.lastUpdate, now, i18n.t.ui.language())}
      </p>
    {/if}
    {#if vault}
      <p class="vault-freshness" title={new Date(vault.lastUpdate).toLocaleString()}>
        {i18n.t.ui.last_scan()}
        {freshness(vault.lastUpdate, now, i18n.t.ui.language())}
      </p>
      <p>{i18n.t.ui.vault_gold()}: {vault.gold}</p>
      <p class="vault-note">
        {i18n.t.ui.changes()}
      </p>
      <div class="vault-categories">
        {#each categories as [key, category]}
          {@const items = Object.entries(history).filter(
            ([itemKey, item]) =>
              itemKey.startsWith('item:') && sameName(item.category, category.label),
          )}
          <details>
            <summary
              ><span>{category.label}</span><span>{category.points.at(-1)?.value ?? '0'}</span><span
                class="vault-delta"
                data-sign={category.delta?.startsWith('-') ? 'loss' : 'gain'}
                >{delta(category.delta)}</span
              ></summary
            >
            {#if items.length}
              <ul class="vault-items">
                {#each items as [itemKey, item]}
                  <li data-item={itemKey}>
                    <span>{item.points.at(-1)?.value ?? '0'} {item.label}</span>
                    {#if item.scanDelta && BigInt(item.scanDelta) !== 0n}
                      <span
                        class="vault-delta"
                        data-sign={item.scanDelta.startsWith('-') ? 'loss' : 'gain'}
                        >{delta(item.scanDelta)}</span
                      >
                    {/if}
                  </li>
                {/each}
              </ul>
            {:else}
              <pre>{vault.categories[category.label] ?? i18n.t.ui.removed()}</pre>
            {/if}
            <button class="btn" type="button" onclick={() => (metric = key)}
              >{i18n.t.ui.plot_category()}</button
            >
          </details>
        {/each}
      </div>
      {#if !categories.length}<p>{i18n.t.ui.empty()}</p>{/if}
      {#if Object.keys(history).length}
        <label
          >{i18n.t.ui.plot()}
          <select class="select" bind:value={metric}>
            {#each Object.entries(history) as [key, entry]}<option value={key}
                >{entry.category ? entry.category : i18n.t.ui.category()} / {entry.label}</option
              >{/each}
          </select>
        </label>
        <label
          >{i18n.t.ui.time_range()}
          <select class="select" bind:value={range}>
            {#each ['day', 'week', 'month', 'threeMonths'] as option}
              <option value={option}>{i18n.t.ui.ranges[option as PlotRange]()}</option>
            {/each}
          </select>
        </label>
        {#if series}<History {series} {now} {range} />{/if}
        <p class="vault-note">
          {i18n.t.ui.history_note()}
        </p>
      {/if}
      {#if forgetting === `${player}:${kind}`}
        <div class="vault-forget" role="alertdialog" aria-label={i18n.t.ui.forget()}>
          <p>{i18n.t.ui.forget_prompt()}</p>
          <div class="vault-forget-actions">
            <button
              class="btn btn-sm preset-filled-error-500"
              type="button"
              onclick={() => {
                plugin.forget(player, kind)
                forgetting = ''
              }}>{i18n.t.ui.forget_confirm()}</button
            >
            <button
              class="btn btn-sm preset-tonal-surface"
              type="button"
              onclick={() => (forgetting = '')}>{i18n.t.ui.cancel()}</button
            >
          </div>
        </div>
      {:else}
        <button
          class="btn btn-sm preset-tonal-error vault-forget-button"
          type="button"
          onclick={() => (forgetting = `${player}:${kind}`)}>{i18n.t.ui.forget()}</button
        >
      {/if}
    {:else}
      <p>
        {i18n.t.ui.no_memory()}
      </p>
    {/if}
  </div>
</PluginSideMenu>
