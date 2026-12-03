<script lang="ts">
  import { fade } from 'svelte/transition'
  import { build, result, clearBuild, orkBuffTenacity, replaceBuild, randomizeBuild } from './lib/store'
  import DraconicAbilityStats from './DraconicAbilityStats.svelte'
  import {
    races, guilds, armors, rings, runes, blades, handles, gloves, essences,
    getGuild, getRace, getArmorPart, getRing, getRune, getEnchant, getPerk,
    getBlade, getHandle, getGlove, getEssence,
    formatStat, formatLabel, applyEnchantmentsToSlot, applyInfusion,
    calcBuildWeapon, isMonkGuild, MONK_RANK_MULTIPLIER,
    type CDRResult
  } from './lib/engine'
  import { setEnchantment, setGuild, moveArmorSlot, canArmorMoveToSlot, moveRingSlot } from './lib/store'
  import type { EnchantSlot, StatMap, StatPrefix, ScalingKey } from './lib/types'
  import { SCALING_TO_BOOST } from './lib/types'
  import { pickHighestDmgType } from './lib/damageTypeResolve'
  import { OFFENSIVE_BOOSTS } from './data/statboost'
  import { enchantments, getEnchant as ge, isExclusiveEnchant } from './lib/engine'
  import EnchantSelect from './lib/EnchantSelect.svelte'
  import RollValue from './lib/ui/RollValue.svelte'
  import { getEnchantTooltipText } from './lib/enchantTooltip'
  import { applyUpgrade, UPGRADE_MAX } from './lib/types'
  import { WEAPON_ARTS, type WeaponArt } from './data/weaponArts'
  import {
    DRAGON_CLAW_BASE_DAMAGE, DRAGON_CLAW_DAMAGE_PER_STACK,
    DRAGON_CLAW_HOLY_HEAL_BASE, DRAGON_CLAW_HOLY_HEAL_PER_STACK,
    DRAGON_CLAW_WATER_HEAL_BASE, DRAGON_CLAW_WATER_HEAL_PER_STACK,
    DRAGON_BUBBLE_BASE_DAMAGE, DRAGON_BUBBLE_DAMAGE_PER_STACK,
    DRAGON_BUBBLE_HOLY_HEAL_BASE, DRAGON_BUBBLE_HOLY_HEAL_PER_STACK,
    DRAGON_BUBBLE_WATER_HEAL_BASE, DRAGON_BUBBLE_WATER_HEAL_PER_STACK,
    UNDO_WINDOW_MS, SEARCH_BLUR_DELAY_MS,
    BOMBER_CHARGE_BASE, BOMBER_CHARGE_PCT_PER_STACK, BOMBER_CHARGE_MISSING_HP_MULT,
    HEAT_DRILL_COOLDOWN,
    getWADisplayName,
  } from './lib/constants'

  import {
    DRAGON_STATE_HP_GATE,
    gateThreshold
  } from './data/Perkbasedmg'
  import { DRACONIC_COLOR_ATTACK_STATS } from './data/draconicColorEffects'
  import EmotionalTracker from './EmotionalTracker.svelte'
  import PropellingFunTracker from './PropellingFunTracker.svelte'
  import PerfectionTracker from './PerfectionTracker.svelte'
  import LevelBar from './LevelBar.svelte'
    import TagFilter from './TagFilter.svelte'
  import StatFilter from './StatFilter.svelte'
  import WeaponStatFilter from './WeaponStatFilter.svelte'
  import BuffList from './BuffList.svelte'
  import { checkWA, getUnmetReqs } from './data/Weaponartcheck'
  import { getEffectiveDraconicInfusionPotency } from './data/draconicBuffs'
  import { formatPerkDescription } from './data/BuffData'
  import { CDR_PERK_DATA } from './data/cdr'
  import { ENCHANTED_SWORD_CD_BY_TYPE } from './lib/constants/rune-base-damage'
  import { calcMaxSummonCount } from './data/SummonData'
  import { POTIONS } from './data/potions'
  import CdrStepsCalc from './CdrStepsCalc.svelte'
  import { RaceModal, GuildModal, AccessorySelectModal, WeaponPartModal } from './lib/modals'
  import AppHeader from './lib/AppHeader.svelte'
  import Toast from './lib/Toast.svelte'
  import Badge from './lib/ui/Badge.svelte'
  import Button from './lib/ui/Button.svelte'
  import { addToast } from './lib/stores/toast'
  import { exportSummaryGrid, scheduleSnapRender } from './lib/snap'

  // keep the share-card PNG cache in sync with build edits (debounced inside snap.ts)
  $: scheduleSnapRender($build)

  type ArmorSlotKey = 'helmet' | 'chestplate' | 'leggings'
  type InfusionArmorSlotKey = 'infusionHelmet' | 'infusionChestplate' | 'infusionLeggings'
  type AnyArmorSlotKey = ArmorSlotKey | InfusionArmorSlotKey
  let draggingArmorSlot: AnyArmorSlotKey | null = null
  let dragOverArmorSlot: AnyArmorSlotKey | null = null
  let selectedArmorSlot: AnyArmorSlotKey | null = null

  const ALL_ARMOR_SLOTS: AnyArmorSlotKey[] = [
    'helmet','chestplate','leggings','infusionHelmet','infusionChestplate','infusionLeggings'
  ]

  $: activeSourceSlot = draggingArmorSlot ?? selectedArmorSlot
  $: armorValidTargets = (() => {
    if (!activeSourceSlot) return null
    const srcName = $build[activeSourceSlot]
    if (!srcName) return null
    const srcTypeMap: Record<AnyArmorSlotKey, 'Helmet' | 'Chestplate' | 'Leggings'> = {
      helmet: 'Helmet', chestplate: 'Chestplate', leggings: 'Leggings',
      infusionHelmet: 'Helmet', infusionChestplate: 'Chestplate', infusionLeggings: 'Leggings',
    }
    const valid = new Set<AnyArmorSlotKey>()
    for (const slot of ALL_ARMOR_SLOTS) {
      if (slot === activeSourceSlot) continue
      if (!canArmorMoveToSlot(srcName, slot)) continue
      const destName = $build[slot]
      if (destName && !canArmorMoveToSlot(destName, activeSourceSlot)) continue
      valid.add(slot)
    }
    return valid
  })()
  $: armorCloneTargets = (dragMode === 'clone' && armorValidTargets) ? new Set([...armorValidTargets].filter(s => !$build[s])) : null

  $: activeRingSource = draggingRing ?? selectedRing
  $: ringValidTargets = (() => {
    if (!activeRingSource) return null
    const srcName = $build[activeRingSource]
    if (!srcName) return null
    const other = activeRingSource === 'ring' ? 'infusionRing' : 'ring'
    const valid = new Set<'ring' | 'infusionRing'>()
    valid.add(other)
    return valid
  })()
  $: ringCloneTargets = (dragMode === 'clone' && ringValidTargets) ? new Set([...ringValidTargets].filter(s => !$build[s])) : null

  function onArmorDragStart(slot: AnyArmorSlotKey, e: DragEvent) {
    draggingArmorSlot = slot
    e.dataTransfer?.setData('text/plain', slot)
    if (e.dataTransfer) e.dataTransfer.effectAllowed = 'move'
  }
  function onArmorDragOver(slot: AnyArmorSlotKey, e: DragEvent) {
    if (!draggingArmorSlot || draggingArmorSlot === slot) return
    if (!canArmorMoveToSlot($build[draggingArmorSlot], slot)) return
    const destName = $build[slot]
    if (destName && !canArmorMoveToSlot(destName, draggingArmorSlot)) return
    e.preventDefault()
    dragOverArmorSlot = slot
  }
  function onArmorDrop(slot: AnyArmorSlotKey, e: DragEvent) {
    e.preventDefault()
    if (draggingArmorSlot) moveArmorSlot(draggingArmorSlot, slot, dragMode === 'clone')
    draggingArmorSlot = null
    dragOverArmorSlot = null
  }
  function onArmorDragEnd() { draggingArmorSlot = null; dragOverArmorSlot = null }

  function onArmorTap(slot: AnyArmorSlotKey) {
    if (!selectedArmorSlot) {
      if (!$build[slot]) return
      selectedArmorSlot = slot
      return
    }
    if (selectedArmorSlot === slot) { selectedArmorSlot = null; return }
    const srcSlot = selectedArmorSlot
    const action = $build[slot] ? 'swap' : dragMode === 'clone' ? 'clone' : 'move'
    moveArmorSlot(srcSlot, slot, dragMode === 'clone')
    selectedArmorSlot = null
    flashTapAction(slot, action)
  }

  function flashTapAction(slot: string, action: string) {
    const el = document.querySelector(`[data-slot="${slot}"]`) as HTMLElement
    if (!el) return
    const badge = ensureActionBadge()
    updateActionBadge(el, action)
    setTimeout(() => { hideActionBadge() }, 900)
    setTimeout(() => { removeActionBadge() }, 1100)
  }

  let draggingRing: 'ring' | 'infusionRing' | null = null
  let dragOverRing: 'ring' | 'infusionRing' | null = null
  let selectedRing: 'ring' | 'infusionRing' | null = null

  function onRingDragStart(target: 'ring' | 'infusionRing', e: DragEvent) {
    draggingRing = target
    e.dataTransfer?.setData('text/plain', target)
    if (e.dataTransfer) e.dataTransfer.effectAllowed = 'move'
  }
  function onRingDragOver(target: 'ring' | 'infusionRing', e: DragEvent) {
    if (!draggingRing || draggingRing === target) return
    e.preventDefault()
    dragOverRing = target
  }
  function onRingDrop(target: 'ring' | 'infusionRing', e: DragEvent) {
    e.preventDefault()
    if (draggingRing && draggingRing !== target) moveRingSlot(draggingRing, target, dragMode === 'clone')
    draggingRing = null
    dragOverRing = null
  }
  function onRingDragEnd() { draggingRing = null; dragOverRing = null }

  function onRingTap(target: 'ring' | 'infusionRing') {
    if (!selectedRing) {
      if (!$build[target]) return
      selectedRing = target
      return
    }
    if (selectedRing === target) { selectedRing = null; return }
    const action = $build[target] ? 'swap' : dragMode === 'clone' ? 'clone' : 'move'
    moveRingSlot(selectedRing, target, dragMode === 'clone')
    selectedRing = null
    flashTapAction(target, action)
  }

  let dragMode: 'move' | 'clone' = 'clone'

  // Grid mouse/touch drag (replaces HTML5 DnD)
  type GridDragKind = 'armor' | 'ring'
  let gridDragging = false
  let gridDragSlot: string | null = null
  let gridDragKind: GridDragKind | null = null
  let gridGhostEl: HTMLElement | null = null
  let gridStartX = 0
  let gridStartY = 0
  let gridGrabOffX = 0
  let gridGrabOffY = 0
  let gridMoved = false
  let gridJustDropped = false
  const GRID_DRAG_THRESHOLD = 5

  let gridTouchDragging = false
  let gridTouchSlot: string | null = null
  let gridTouchKind: GridDragKind | null = null
  let gridTouchGhost: HTMLElement | null = null
  let gridTouchStartX = 0
  let gridTouchStartY = 0
  let gridTouchGrabX = 0
  let gridTouchGrabY = 0
  let gridTouchMoved = false
  const GRID_TOUCH_THRESHOLD = 8

  let gridActionLabel = ''
  let gridActionBadgeEl: HTMLDivElement | null = null

  function ensureActionBadge(): HTMLDivElement {
    if (!gridActionBadgeEl) {
      gridActionBadgeEl = document.createElement('div')
      gridActionBadgeEl.className = 'grid-action-badge'
      document.body.appendChild(gridActionBadgeEl)
    }
    return gridActionBadgeEl
  }

  function updateActionBadge(ghostEl: HTMLElement | null, action: string) {
    const badge = ensureActionBadge()
    if (!ghostEl || !action) {
      badge.style.opacity = '0'
      badge.style.transform = 'scale(0.7)'
      gridActionLabel = ''
      return
    }
    if (gridActionLabel !== action) {
      gridActionLabel = action
      badge.textContent = action === 'clone' ? 'Clone' : action === 'move' ? 'Move' : 'Swap'
      badge.classList.toggle('grid-action-badge--clone', action === 'clone')
      badge.classList.toggle('grid-action-badge--swap', action === 'swap')
      badge.classList.toggle('grid-action-badge--move', action === 'move')
      badge.style.animation = 'none'
      badge.offsetHeight
      badge.style.animation = 'badgePop 0.25s ease-out'
    }
    const gr = ghostEl.getBoundingClientRect()
    badge.style.left = (gr.left + gr.width / 2) + 'px'
    badge.style.top = (gr.bottom + 6) + 'px'
    badge.style.opacity = '1'
    badge.style.transform = 'scale(1)'
  }

  function hideActionBadge() {
    if (gridActionBadgeEl) {
      gridActionBadgeEl.style.opacity = '0'
      gridActionBadgeEl.style.transform = 'scale(0.7)'
    }
    gridActionLabel = ''
  }

  function removeActionBadge() {
    if (gridActionBadgeEl) {
      gridActionBadgeEl.remove()
      gridActionBadgeEl = null
    }
    gridActionLabel = ''
  }

  function getGridDragAction(kind: GridDragKind, src: string | null, tgt: string | null): string {
    if (!src || !tgt || src === tgt) return ''
    if (kind === 'armor') {
      const destName = $build[tgt as AnyArmorSlotKey]
      if (destName) return 'swap'
      return dragMode === 'clone' ? 'clone' : 'move'
    } else {
      const destName = $build[tgt as 'ring' | 'infusionRing']
      if (destName) return 'swap'
      return dragMode === 'clone' ? 'clone' : 'move'
    }
  }

  function createGridGhost(src: HTMLElement) {
    const ghost = src.cloneNode(true) as HTMLElement
    const r = src.getBoundingClientRect()
    Object.assign(ghost.style, {
      position: 'fixed', zIndex: '9999', pointerEvents: 'none',
      width: r.width + 'px', height: r.height + 'px', opacity: '0.92',
      boxShadow: '0 12px 40px rgba(0,0,0,.5), 0 0 0 2px rgba(74,222,128,.5), 0 0 20px rgba(74,222,128,.15)',
      borderRadius: '8px', border: '1px solid rgba(74,222,128,.4)',
      background: 'var(--surface-2, #1a1a2e)',
      touchAction: 'none', userSelect: 'none', transition: 'none', willChange: 'transform',
    })
    document.body.appendChild(ghost)
    return ghost
  }

  function gridHitTest(x: number, y: number): string | null {
    if (gridGhostEl) gridGhostEl.style.display = 'none'
    if (gridTouchGhost) gridTouchGhost.style.display = 'none'
    const els = document.elementsFromPoint(x, y)
    if (gridGhostEl) gridGhostEl.style.display = ''
    if (gridTouchGhost) gridTouchGhost.style.display = ''
    for (const el of els) {
      const cell = (el as HTMLElement).closest?.('[data-slot]') as HTMLElement | null
      if (cell?.dataset?.slot) return cell.dataset.slot
    }
    return null
  }

  function handleGridMouseDown(e: MouseEvent, slot: string, kind: GridDragKind) {
    if (e.button !== 0) return
    if (kind === 'armor' && !$build[slot as AnyArmorSlotKey]) return
    if (kind === 'ring' && !$build[slot as 'ring' | 'infusionRing']) return
    const el = e.currentTarget as HTMLElement
    const r = el.getBoundingClientRect()
    gridStartX = e.clientX; gridStartY = e.clientY
    gridGrabOffX = e.clientX - r.left; gridGrabOffY = e.clientY - r.top
    gridDragSlot = slot; gridDragKind = kind; gridMoved = false
    document.addEventListener('mousemove', onGridMouseMove)
    document.addEventListener('mouseup', onGridMouseUp)
  }

  function onGridMouseMove(e: MouseEvent) {
    const dx = Math.abs(e.clientX - gridStartX)
    const dy = Math.abs(e.clientY - gridStartY)
    if (!gridMoved && dx < GRID_DRAG_THRESHOLD && dy < GRID_DRAG_THRESHOLD) return
    if (!gridMoved) {
      gridMoved = true; gridDragging = true
      const src = document.querySelector(`[data-slot="${gridDragSlot}"]`) as HTMLElement
      if (src) gridGhostEl = createGridGhost(src)
      document.body.style.cursor = 'grabbing'
      if (gridDragKind === 'armor') draggingArmorSlot = gridDragSlot as AnyArmorSlotKey
      else draggingRing = gridDragSlot as 'ring' | 'infusionRing'
    }
    if (gridGhostEl) {
      gridGhostEl.style.left = (e.clientX - gridGrabOffX) + 'px'
      gridGhostEl.style.top = (e.clientY - gridGrabOffY) + 'px'
    }
    const target = gridHitTest(e.clientX, e.clientY)
    if (gridDragKind === 'armor') {
      if (target && target !== gridDragSlot) {
        const srcName = $build[gridDragSlot as AnyArmorSlotKey]
        if (srcName && canArmorMoveToSlot(srcName, target as AnyArmorSlotKey)) {
          const destName = $build[target as AnyArmorSlotKey]
          if (!destName || canArmorMoveToSlot(destName, gridDragSlot as AnyArmorSlotKey)) { dragOverArmorSlot = target as AnyArmorSlotKey }
          else { dragOverArmorSlot = null }
        } else { dragOverArmorSlot = null }
      } else { dragOverArmorSlot = null }
    } else {
      if (target && target !== gridDragSlot && (target === 'ring' || target === 'infusionRing')) { dragOverRing = target as 'ring' | 'infusionRing' }
      else { dragOverRing = null }
    }
    const hasTarget = (gridDragKind === 'armor') ? !!dragOverArmorSlot : !!dragOverRing
    updateActionBadge(gridGhostEl, hasTarget ? getGridDragAction(gridDragKind!, gridDragSlot, target) : '')
  }

  function onGridMouseUp() {
    document.removeEventListener('mousemove', onGridMouseMove)
    document.removeEventListener('mouseup', onGridMouseUp)
    document.body.style.cursor = ''
    if (gridMoved && gridDragSlot) {
      gridJustDropped = true
      setTimeout(() => gridJustDropped = false, 300)
      if (gridDragKind === 'armor' && draggingArmorSlot && dragOverArmorSlot) moveArmorSlot(draggingArmorSlot, dragOverArmorSlot, dragMode === 'clone')
      else if (gridDragKind === 'ring' && draggingRing && dragOverRing && draggingRing !== dragOverRing) moveRingSlot(draggingRing, dragOverRing, dragMode === 'clone')
    }
    if (gridGhostEl) { gridGhostEl.remove(); gridGhostEl = null }
    removeActionBadge()
    draggingArmorSlot = null; dragOverArmorSlot = null
    draggingRing = null; dragOverRing = null
    gridDragging = false; gridDragSlot = null; gridDragKind = null; gridMoved = false
  }

  function handleGridTouchStart(e: TouchEvent, slot: string, kind: GridDragKind) {
    if (kind === 'armor' && !$build[slot as AnyArmorSlotKey]) return
    if (kind === 'ring' && !$build[slot as 'ring' | 'infusionRing']) return
    const t = e.touches[0]
    const el = e.currentTarget as HTMLElement
    const r = el.getBoundingClientRect()
    gridTouchStartX = t.clientX; gridTouchStartY = t.clientY
    gridTouchGrabX = t.clientX - r.left; gridTouchGrabY = t.clientY - r.top
    gridTouchSlot = slot; gridTouchKind = kind; gridTouchMoved = false
    document.addEventListener('touchmove', onGridTouchMove, { passive: false })
    document.addEventListener('touchend', onGridTouchEnd)
    document.addEventListener('touchcancel', onGridTouchEnd)
  }

  function onGridTouchMove(e: TouchEvent) {
    e.preventDefault()
    const t = e.touches[0]
    const dx = Math.abs(t.clientX - gridTouchStartX)
    const dy = Math.abs(t.clientY - gridTouchStartY)
    if (!gridTouchMoved && dx < GRID_TOUCH_THRESHOLD && dy < GRID_TOUCH_THRESHOLD) return
    if (!gridTouchMoved) {
      gridTouchMoved = true; gridTouchDragging = true
      const src = document.querySelector(`[data-slot="${gridTouchSlot}"]`) as HTMLElement
      if (src) gridTouchGhost = createGridGhost(src)
      if (gridTouchKind === 'armor') draggingArmorSlot = gridTouchSlot as AnyArmorSlotKey
      else draggingRing = gridTouchSlot as 'ring' | 'infusionRing'
    }
    if (gridTouchGhost) {
      gridTouchGhost.style.left = (t.clientX - gridTouchGrabX) + 'px'
      gridTouchGhost.style.top = (t.clientY - gridTouchGrabY - 80) + 'px'
    }
    const target = gridHitTest(t.clientX, t.clientY)
    if (gridTouchKind === 'armor') {
      if (target && target !== gridTouchSlot) {
        const srcName = $build[gridTouchSlot as AnyArmorSlotKey]
        if (srcName && canArmorMoveToSlot(srcName, target as AnyArmorSlotKey)) {
          const destName = $build[target as AnyArmorSlotKey]
          if (!destName || canArmorMoveToSlot(destName, gridTouchSlot as AnyArmorSlotKey)) { dragOverArmorSlot = target as AnyArmorSlotKey }
          else { dragOverArmorSlot = null }
        } else { dragOverArmorSlot = null }
      } else { dragOverArmorSlot = null }
    } else {
      if (target && target !== gridTouchSlot && (target === 'ring' || target === 'infusionRing')) { dragOverRing = target as 'ring' | 'infusionRing' }
      else { dragOverRing = null }
    }
    const hasTarget = (gridTouchKind === 'armor') ? !!dragOverArmorSlot : !!dragOverRing
    updateActionBadge(gridTouchGhost, hasTarget ? getGridDragAction(gridTouchKind!, gridTouchSlot, target) : '')
  }

  function onGridTouchEnd() {
    document.removeEventListener('touchmove', onGridTouchMove)
    document.removeEventListener('touchend', onGridTouchEnd)
    document.removeEventListener('touchcancel', onGridTouchEnd)
    if (gridTouchMoved && gridTouchSlot) {
      gridJustDropped = true
      setTimeout(() => gridJustDropped = false, 300)
      if (gridTouchKind === 'armor' && draggingArmorSlot && dragOverArmorSlot) moveArmorSlot(draggingArmorSlot, dragOverArmorSlot, dragMode === 'clone')
      else if (gridTouchKind === 'ring' && draggingRing && dragOverRing && draggingRing !== dragOverRing) moveRingSlot(draggingRing, dragOverRing, dragMode === 'clone')
    }
    if (gridTouchGhost) { gridTouchGhost.remove(); gridTouchGhost = null }
    removeActionBadge()
    draggingArmorSlot = null; dragOverArmorSlot = null
    draggingRing = null; dragOverRing = null
    gridTouchDragging = false; gridTouchSlot = null; gridTouchKind = null; gridTouchMoved = false
  }

  function toggleCdrPerk(perkName: string) {
    build.update(s => {
      const toggles = s.cdrToggles ?? {}
      return {
        ...s,
        cdrToggles: {
          ...toggles,
          [perkName]: toggles[perkName] === false ? true : false,
        },
      }
    })
  }

  $: toggleableCdrPerks = Object.keys(CDR_PERK_DATA).filter(name =>
    CDR_PERK_DATA[name].toggleable && ($result.perks[name] ?? 0) > 0
  )
  $: {
    const _maxSummons = calcMaxSummonCount($result.perks)
    if ($build.summonCount !== _maxSummons) {
      build.update(s => ({ ...s, summonCount: _maxSummons }))
    }
  }

  $: _dragonStateAmt = $result.perks['Dragon State'] ?? 0
  $: _dragonStateThreshold = _dragonStateAmt > 0 ? gateThreshold(DRAGON_STATE_HP_GATE, _dragonStateAmt) : undefined
  $: _weightySlamAmt = $result.perks['Weighty Slam'] ?? 0
  $: _bomberChargeAmt = $result.perks['Bomber Charge'] ?? 0

  let weaponStatFilter: Map<string, 'include' | 'exclude'> = new Map()
  let weaponStatFilterRef: WeaponStatFilter

  let statFilterSortMode:'highest'|'lowest'|'alphabetical'|'most-effective'|'brawny'='highest'
  let weaponStatFilterSortMode:'highest'|'lowest'|'alphabetical'= 'highest'
  let weaponAtkSpeedSortMode: 'default' | 'highest' | 'lowest' = 'default'

  function computeArmorEffectiveBoost(
    armorStats: Record<string, number>,
    weaponScalings: Record<string, number>,
    statMultiplier: number = 1
  ): number {
    let total = 0
    for (const [key, scalingVal] of Object.entries(weaponScalings)) {
      const boostKey = SCALING_TO_BOOST[key]
      if (!boostKey) continue
      total += scalingVal * (armorStats[boostKey] ?? 0)
    }
    return Math.round(total * statMultiplier * 100) / 100
  }

  function computeArmorBrawnyEffectiveBoost(
    armorStats: Record<string, number>,
    weaponScalings: Record<string, number>,
    brawnyAmt: number,
    statMultiplier: number = 1
  ): number {
    const convRate = Math.min(brawnyAmt, 1.0)
    const s: Record<string, number> = { ...armorStats }
    let gained = 0
    for (const key of OFFENSIVE_BOOSTS) {
      if (key === 'physicalBoost') continue
      const val = s[key] ?? 0
      if (val <= 0) continue
      const c = val * convRate
      s[key] = val - c
      gained += c
    }
    s['physicalBoost'] = (s['physicalBoost'] ?? 0) + gained
    return computeArmorEffectiveBoost(s, weaponScalings, statMultiplier)
  }

  $: _armorSortScalings = weaponResult?.scalings ?? {}
  $: _brawnyPerkAmt = $result.perks['Brawny'] ?? 0
  $: _armorSortActive = (statFilterSortMode === 'most-effective' || statFilterSortMode === 'brawny') && Object.keys(_armorSortScalings).length > 0

function weaponMatchesFilter(item: any): boolean {
  if (weaponStatFilter.size === 0) return true;
  for (const [key, state] of weaponStatFilter) {
    const val = item[key] ?? item.stats?.[key] ?? 0;
    if (state === 'include' && !(val > 0)) return false;
    if (state === 'exclude' &&   val > 0)  return false;
  }
  return true;
}

  let activeAppTab: 'overview' | 'analyze' = 'overview'

  let _analyzerPromise: Promise<typeof import('./DamageAnalyzer.svelte')> | null = null
  const loadAnalyzer = () => (_analyzerPromise ??= import('./DamageAnalyzer.svelte'))

  function switchTab(tab: 'overview' | 'analyze') {
    if (tab === activeAppTab) return
    if (tab === 'analyze') void loadAnalyzer()
    activeAppTab = tab
  }

  import type { BuildState } from './lib/types'
  let _previousBuild: BuildState | null = null
  let _undoVisible = false
  let _undoTimer: ReturnType<typeof setTimeout> | null = null

  function handleClearBuild() {
    _previousBuild = { ...$build, enchantments: JSON.parse(JSON.stringify($build.enchantments)) }
    clearBuild()
    _undoVisible = true
    if (_undoTimer) clearTimeout(_undoTimer)
    _undoTimer = setTimeout(() => { _undoVisible = false; _previousBuild = null }, UNDO_WINDOW_MS)
    addToast('Build cleared', 'info')
  }

  function handleUndo() {
    if (!_previousBuild) return
    replaceBuild(_previousBuild)
    _previousBuild = null
    _undoVisible = false
    if (_undoTimer) { clearTimeout(_undoTimer); _undoTimer = null }
  }

  function handleRandomBuild() {
    _previousBuild = { ...$build, enchantments: JSON.parse(JSON.stringify($build.enchantments)) }
    randomizeBuild()
    _undoVisible = true
    if (_undoTimer) clearTimeout(_undoTimer)
    _undoTimer = setTimeout(() => { _undoVisible = false; _previousBuild = null }, UNDO_WINDOW_MS)
    addToast('Random build generated', 'info')
  }

  function toggleUpgrade(key: 'upgradeHelmet'|'upgradeChestplate'|'upgradeLeggings'|'upgradeRing'|'upgradeRune') {
    build.update(s => ({...s, [key]: (s[key] + 1) % (UPGRADE_MAX + 1)}))
  }

  function adjustStoredCorruption(delta: number) {
    build.update(s => ({
      ...s,
      storedCorruptionAmount: Math.max(0, Math.floor((s.storedCorruptionAmount ?? 0) + delta)),
    }))
  }
 
  function clampStoredCorruption() {
    build.update(s => ({
      ...s,
      storedCorruptionAmount: Math.max(0, Math.floor(s.storedCorruptionAmount ?? 0)),
    }))
  }

  $: storedCorruptionAmt = $build.storedCorruptionAmount ?? 0
  $: storedCorruptionDurationMult = Math.round((1 + storedCorruptionAmt * 0.1) * 100) / 100
  $: storedCorruptionDmgTakenPct = Math.round(storedCorruptionAmt * 5 * 100) / 100

    import { tick, onMount } from 'svelte'

  let waHydrated = false
  onMount(async () => {
    await tick()
    waHydrated = true
    if (potionBtnEl) toastOffsetTop = potionBtnEl.getBoundingClientRect().bottom + 12
  })

  $: isDraggingArmor = !!draggingArmorSlot || !!selectedArmorSlot
  $: isDraggingRing = !!draggingRing || !!selectedRing

  type ModalType = 'race' | 'guild' | 'armor-helmet' | 'armor-chestplate' | 'armor-leggings' | 'infusion-helmet' | 'infusion-chestplate' | 'infusion-leggings' | 'ring' | 'infusion-ring' | 'rune' | 'blade' | 'handle' | 'glove' | 'essence' | null
  let activeModal: ModalType = null
  let modalSearch = ''
  function openModal(m: ModalType) { activeModal = m; modalSearch = ''; statFilter = new Map() }
  function closeModal() { activeModal = null; modalSearch = '' }


  function matchSearch(name: string, perkNames: string[] = []): boolean {
    if (!modalSearch.trim()) return true
    const q = modalSearch.toLowerCase()
    if (name.toLowerCase().includes(q)) return true
    return perkNames.some(p => p.toLowerCase().includes(q))
  }

  // blades/handles/gloves/essences carry a perks[] array
  function getPerkNames(data: any): string[] {
    if (!data) return []
    const names: string[] = []
    if (data.perkName) names.push(data.perkName)
    if (Array.isArray(data.perks)) data.perks.forEach((p: any) => p?.name && names.push(p.name))
    return names
  }


  let showDetailsPanel = true
  let showPerksPanel = true
  let showPotionsDrawer = false
  let potionBtnEl: HTMLButtonElement | null = null
  let potionPopPos = { top: '0px', bottom: 'auto', left: 0 }
  let toastOffsetTop = 16
  let activePerksTab: 'perks' | 'boosts' = 'perks'
  let activeDetailsTab: 'selection' | 'weapon' = 'selection'

  let inlineEnchantSlot: EnchantSlot | null = null
  function toggleInlineEnchant(slot: EnchantSlot) {
    inlineEnchantSlot = inlineEnchantSlot === slot ? null : slot
  }

  let swapMode: EnchantSlot | null = null
  const ENCHANT_SLOTS: EnchantSlot[] = ['helmet', 'chestplate', 'leggings', 'ring', 'rune']

  function enterSwapMode() {
    if (inlineEnchantSlot) {
      swapMode = inlineEnchantSlot
      inlineEnchantSlot = null
    }
  }

  function exitSwapMode() {
    swapMode = null
  }

  function handleSwapClick(targetSlot: EnchantSlot) {
    if (!swapMode || swapMode === targetSlot) return
    const sourceSlot: EnchantSlot = swapMode
    build.update(s => {
      const nextEnchantments = { ...s.enchantments }
      const sourceEnchants = [...nextEnchantments[sourceSlot]] as [string, string, string]
      const targetEnchants = [...nextEnchantments[targetSlot]] as [string, string, string]
      nextEnchantments[sourceSlot] = targetEnchants
      nextEnchantments[targetSlot] = sourceEnchants
      return { ...s, enchantments: nextEnchantments }
    })
    exitSwapMode()
  }

  function handleEnchantButtonClick(slot: EnchantSlot) {
    if (swapMode) {
      handleSwapClick(slot)
    } else {
      toggleInlineEnchant(slot)
    }
  }
  $: guildData = getGuild($build.guild)
  $: isMonk = isMonkGuild($build.guild)

  $: raceArmorPen = (() => {
    const race = getRace($build.race)
    return (race?.statModifiers as Record<string,number> | undefined)?.armorPenetration ?? 0
  })()
$: gladRageArmorPen = (() => {
  if (($result.perks['Gladiatorial Rage'] ?? 0) <= 0) return 0
  const BOOST_KEYS = ['dexterityBoost','physicalBoost','magicBoost','fireBoost','waterBoost','earthBoost','airBoost','hexBoost','holyBoost']
  const highestBoost = Math.max(0, ...BOOST_KEYS.map(k => ($result.stats as Record<string,number>)[k] ?? 0))
  return highestBoost / 15
})()

$: _effectiveTenacity = ($result.stats.tenacity ?? 0) + $orkBuffTenacity

$: statRows = Object.entries($result.stats).filter(([k, v]) => {
    if (k === 'shield') return false
    if (k === 'armorPenetration') {
      const displayVal = (v as number) - raceArmorPen - gladRageArmorPen
      return Math.round(displayVal * 100) !== 0
    }
    return v !== 0
  }).map(([k, v]) => {
    if (k === 'armorPenetration') return [k, (v as number) - raceArmorPen - gladRageArmorPen] as [string, number]
    if (k === 'tenacity') return [k, _effectiveTenacity] as [string, number]
    return [k, v] as [string, number]
  }).sort(([a],[b]) => a.localeCompare(b))

  $: perkRows = Object.entries({ ...$result.perks, ...$result.basePerks }).filter(([,v]) => v > 0).sort(([a],[b]) => a.localeCompare(b))
  $: cdr = $result.cdr
  $: isDraconic = $build.guild === 'Draconic'

  const DRACO_COLORS = DRACONIC_COLOR_ATTACK_STATS.map(c => ({
    id: c.color,
    label: c.label,
    color: c.colorHex,
    stat: c.stat
  }))

  $: isDragonBlooded = $build.race === 'DRAGON BLOODED'
  $: dracoColor = isDragonBlooded ? (DRACO_COLORS.find(c => c.id === $build.draconicColor) ?? null) : null
  $: effectiveDraconicColor = isDragonBlooded ? ($build.draconicColor || 'physical') : 'physical'

  const DRACONIC_ABILITIES: Array<{ id: string; label: string }> = [
    { id: 'claw',     label: 'Dragon Claw' },
    { id: 'infusion', label: 'Dragon Infusion' },
    { id: 'bubble',   label: 'Dragon Bubble' },
  ]

  $: selectedDraconicAbility = DRACONIC_ABILITIES.find(a => a.id === $build.draconicRuneInfusion) ?? null

  function selectDraconicAbility(id: string) {
    build.update(s => ({ ...s, draconicRuneInfusion: s.draconicRuneInfusion === id ? '' : id }))
  }

  function cycleDraconicAbility() {
    const ids = DRACONIC_ABILITIES.map(a => a.id)
    const idx = ids.indexOf($build.draconicRuneInfusion)
    build.update(s => ({ ...s, draconicRuneInfusion: ids[(idx + 1) % ids.length] }))
  }

  function linearDmg(base: number, perStack: number, pa: number) { return base + perStack * pa }
  function linearHeal(base: number, perStack: number, pa: number) { return +(base + perStack * pa).toFixed(3) }

  $: draconicPerkAmt = (() => {
    const p = $result.perks['Draconic Blood'] ?? 0
    return Math.round(p * 100) / 100
  })()
  $: dragonInfusionPreviewPotency = getEffectiveDraconicInfusionPotency($build.guild, 'infusion', effectiveDraconicColor, draconicPerkAmt, $result.perks)

  $: draconicBaseCDs = { claw: 5, infusion: 35, bubble: 7 }
  $: draconicColorEffectRows = (() => {
    if (!isDragonBlooded) return []
    const amt = draconicPerkAmt
    const c = $build.draconicColor
    if (!c) return []
    const rows: Array<{k: string, v: string}> = []
    if (c === 'air') {
      rows.push({ k: 'Atk Speed',  v: `+${Math.round(amt * 10 * 100)/100}% ` })
      rows.push({ k: 'Knockback',  v: `+${Math.round(amt * 20 * 100)/100}% ` })
    } else if (c === 'fire') {
      rows.push({ k: 'Burn Chance', v: '100% (proc-affected)' })
      rows.push({ k: 'Burn Potency',v: `+${Math.round(amt * 15 * 100)/100}% ` })
    } else if (c === 'hex') {
      rows.push({ k: 'Debuff Pot.',  v: `+${Math.round(amt * 5 * 100)/100}% ` })
      rows.push({ k: 'Debuff Dur.',  v: `+${Math.round(amt * 15 * 100)/100}% ` })
    } else if (c === 'holy') {
      rows.push({ k: 'Healing',     v: `+${Math.round(amt * 10 * 100)/100}% ` })
      rows.push({ k: 'Buff Potency',v: `+${Math.round(amt * 5 * 100)/100}% ` })
    } else if (c === 'water') {
      rows.push({ k: 'Debuff Immunity', v: 'Active' })
      rows.push({ k: 'Pulse CD',    v: `${Math.max(1, 8 - amt)}s (heal 0.1 · 1.0 Water)` })
    } else if (c === 'earth') {
      rows.push({ k: 'Poise Dmg',   v: `+${Math.round(amt * 15 * 100)/100}% ` })
      rows.push({ k: 'Stun Resist', v: `+${Math.round(amt * 0.15 * 1000)/1000} ` })
    }
    return rows
  })()
  $: draconicFinalCDs = {
    claw:     Math.max(1, Math.floor(draconicBaseCDs.claw * cdr.runeCDR)),
    infusion: Math.max(1, Math.floor(draconicBaseCDs.infusion * cdr.runeCDR)),
    bubble:   Math.max(1, Math.floor(draconicBaseCDs.bubble * cdr.runeCDR)),
  }
  $: draconicHasCDR = cdr.runeCDR < 1.0 || cdr.runeSetCD != null
  $: _draconicAirMult = isDragonBlooded && $build.draconicColor === 'air' ? 0.75 : 1
  $: draconicClawFinalCD   = Math.max(1, Math.floor(draconicBaseCDs.claw   * cdr.runeCDR * _draconicAirMult))
  $: draconicBubbleFinalCD = Math.max(1, Math.floor(draconicBaseCDs.bubble * cdr.runeCDR * _draconicAirMult))
  $: draconicClawBubbleHasCDR = draconicHasCDR || (isDragonBlooded && $build.draconicColor === 'air')
  $: selectedDracoBaseCD = $build.draconicRuneInfusion === 'claw' ? draconicBaseCDs.claw
    : $build.draconicRuneInfusion === 'infusion' ? draconicBaseCDs.infusion
    : $build.draconicRuneInfusion === 'bubble' ? draconicBaseCDs.bubble
    : NaN
  $: selectedDracoFinalCD = $build.draconicRuneInfusion === 'claw' ? draconicClawFinalCD
    : $build.draconicRuneInfusion === 'infusion' ? draconicFinalCDs.infusion
    : $build.draconicRuneInfusion === 'bubble' ? draconicBubbleFinalCD
    : NaN
  $: selectedDracoHasCDR = $build.draconicRuneInfusion === 'claw' || $build.draconicRuneInfusion === 'bubble'
    ? draconicClawBubbleHasCDR
    : $build.draconicRuneInfusion === 'infusion' ? draconicHasCDR
    : false
  $: hasRuneCDR = cdr.runeCDR !== 1.0 || cdr.runeSetCD != null
  $: hasWACDR = cdr.waCDR !== 1.0

  $: effRuneCd = $build.rune === 'Enchanted Sword Rune'
    ? ENCHANTED_SWORD_CD_BY_TYPE[$build.enchantedSwordType] ?? 10
    : $build.rune === 'Foot Dive Rune'
      ? ($build.footDiveHit ? 5 : 25)
      : getRune($build.rune)?.cooldown ?? 10

  $: shrineActive = $build.shrineActive
  $: selectedWA = (() => {
    const found = WEAPON_ARTS.find(wa => wa.name === $build.selectedWeaponArt)
    if (found && availableWeaponArts.some(wa => wa.name === found.name)) return found
    return availableWeaponArts[0] ?? WEAPON_ARTS[0]
  })()

  $: _waDisplayName = getWADisplayName(selectedWA.name, $result.perks)
  $: _heatDrillAmt = $result.perks['Heat Drill'] ?? 0
  $: _waCooldown = (_heatDrillAmt > 0 && (selectedWA.name === 'Lunge' || selectedWA.name === 'Barrage')) ? HEAT_DRILL_COOLDOWN : selectedWA.cooldown

  $: monkGlovePerkBonus = (() => {
    if (!isMonk || !weaponResult?.part1Name) return 0
    // rank 1 = 0, rank 2 = +1, rank 3 = +2
    return Math.max(0, $build.guildRank - 1)
  })()

  $: monkGloveStatMult = (() => {
    if (!isMonk) return 1
    // rank 1 = 1.0, rank 2 = 1.25, rank 3 = 1.5
    return 1 + Math.max(0, $build.guildRank - 1) * MONK_RANK_MULTIPLIER
  })()

  let enchantCats: Record<EnchantSlot, 'unAscended' | 'Ascended'> = {
    helmet: 'unAscended', chestplate: 'unAscended', leggings: 'unAscended',
    ring: 'unAscended', rune: 'unAscended'
  }
  $: {
    const slots: EnchantSlot[] = ['helmet', 'chestplate', 'leggings', 'ring', 'rune']
    let dirty = false
    for (const slot of slots) {
      const first = $build.enchantments[slot].find(Boolean)
      if (first) {
        const e = ge(first)
        const cat = (e?.category ?? 'unAscended') as 'unAscended' | 'Ascended'
        if (enchantCats[slot] !== cat) {
          enchantCats[slot] = cat
          dirty = true
        }
      }
    }
    if (dirty) enchantCats = { ...enchantCats }
  }
  function toggleEnchantCat(slot: EnchantSlot) {
    enchantCats[slot] = enchantCats[slot] === 'unAscended' ? 'Ascended' : 'unAscended'
    enchantCats = { ...enchantCats }
    build.update(s => ({ ...s, enchantments: { ...s.enchantments, [slot]: ['','',''] as [string,string,string] } }))
  }

  function enchantOpts(slot: EnchantSlot, exclude1: string, exclude2: string) {
    const cat = enchantCats[slot]
    return enchantments.filter(e => e.category === cat && e.name !== exclude1 && e.name !== exclude2)
  }

  function isExclSlot(slot: EnchantSlot): boolean {
    return isExclusiveEnchant(ge($build.enchantments[slot][0]))
  }

  function hasEnchants(slot: EnchantSlot): boolean {
    return $build.enchantments[slot].some(Boolean)
  }

  function clearEnchants(slot: EnchantSlot) {
    build.update(s => ({ ...s, enchantments: { ...s.enchantments, [slot]: ['','',''] as [string,string,string] } }))
  }

  function swapEnchantIndices(slot: EnchantSlot, i: 0|1|2, j: 0|1|2) {
    build.update(s => {
      const next = [...s.enchantments[slot]] as [string,string,string]
      ;[next[i], next[j]] = [next[j], next[i]]
      return { ...s, enchantments: { ...s.enchantments, [slot]: next } }
    })
  }

function applyEnchantToAll(slot: EnchantSlot) {
  const current = $build.enchantments[slot]
  const currentCat = enchantCats[slot]
  
  build.update(s => {
    const updated = { ...s.enchantments }
    const allSlots: EnchantSlot[] = ['helmet', 'chestplate', 'leggings', 'ring', 'rune']
    for (const s2 of allSlots) {
      if (s2 !== slot) {
        updated[s2] = [...current] as [string, string, string]
      }
    }
    return { ...s, enchantments: updated }
  })
  const allSlots: EnchantSlot[] = ['helmet', 'chestplate', 'leggings', 'ring', 'rune']
  for (const s2 of allSlots) {
    if (s2 !== slot) {
      enchantCats[s2] = currentCat
    }
  }
  enchantCats = { ...enchantCats }
}

  $: iepSlot = inlineEnchantSlot
  $: iepS0 = iepSlot ? $build.enchantments[iepSlot][0] : ''
  $: iepS1 = iepSlot ? $build.enchantments[iepSlot][1] : ''
  $: iepS2 = iepSlot ? $build.enchantments[iepSlot][2] : ''
  $: exclMap = {
    helmet:     isExclusiveEnchant(ge($build.enchantments.helmet[0])),
    chestplate: isExclusiveEnchant(ge($build.enchantments.chestplate[0])),
    leggings:   isExclusiveEnchant(ge($build.enchantments.leggings[0])),
    ring:       isExclusiveEnchant(ge($build.enchantments.ring[0])),
    rune:       isExclusiveEnchant(ge($build.enchantments.rune[0]))
  }
  $: iepExcl = iepSlot ? exclMap[iepSlot] : false
  $: iepHasEnchants = !!(iepS0 || iepS1 || iepS2)
  $: iepCat = iepSlot ? enchantCats[iepSlot] : 'unAscended'
  $: iepOpts0 = iepSlot ? enchantments.filter(e => e.category === enchantCats[iepSlot] && e.name !== iepS1 && e.name !== iepS2) : []
  $: iepOpts1 = iepSlot ? enchantments.filter(e => e.category === enchantCats[iepSlot] && e.name !== iepS0 && e.name !== iepS2) : []
  $: iepOpts2 = iepSlot ? enchantments.filter(e => e.category === enchantCats[iepSlot] && e.name !== iepS0 && e.name !== iepS1) : []

  let showSuggestions = false
  let modalCandidates: Array<{label: string; type: 'name' | 'perk'}> = []
  let modalSuggestions: Array<{label: string; type: 'name' | 'perk'}> = []
  let noExactResults = false
  let didYouMean: Array<{label: string; type: 'name' | 'perk'; score?: number}> = []

  function substringLevenshtein(query: string, candidate: string): number {
    const q = query.toLowerCase().trim();
    const c = candidate.toLowerCase().trim();
    
    if (!q) return 0;
    if (c.includes(q)) return 0;

    const m = q.length;
    const n = c.length;
    
    const dp: number[][] = Array.from({ length: m + 1 }, () => Array(n + 1).fill(0));
    
    for (let i = 0; i <= m; i++) dp[i][0] = i;

    for (let i = 1; i <= m; i++) {
      for (let j = 1; j <= n; j++) {
        if (q[i - 1] === c[j - 1]) {
          dp[i][j] = dp[i - 1][j - 1];
        } else {
          dp[i][j] = 1 + Math.min(
            dp[i - 1][j],
            dp[i][j - 1],
            dp[i - 1][j - 1]
          );
        }
      }
    }
    return Math.min(...dp[m]);
  }

  $: {
    if (!activeModal) {
      modalCandidates = [];
    } else {
      const out: Array<{label: string; type: 'name'|'perk'}> = [];
      const seen = new Set<string>();
      
      const add = (label: string, type: 'name'|'perk') => {
        if (!label) return;
        const key = `${label.toLowerCase()}||${type}`;
        if (!seen.has(key)) { 
          seen.add(key); 
          out.push({ label, type }); 
        }
      }
      const ARMOR_SLOT_MODALS = new Set([
        'armor-helmet', 'armor-chestplate', 'armor-leggings',
        'infusion-helmet', 'infusion-chestplate', 'infusion-leggings',
      ]);
      if (activeModal === 'race') {
        races.forEach(r => add(r.name, 'name'));
      } else if (activeModal === 'guild') {
        guilds.forEach(g => {
          add(g.name, 'name');
          g.ranks.forEach(r => (r.perks ?? []).forEach((p: any) => add(p.name, 'perk')));
        });
      } else if (ARMOR_SLOT_MODALS.has(activeModal)) {
        const slotName = activeModal.endsWith('helmet') ? 'Helmet' 
                      : activeModal.endsWith('chestplate') ? 'Chestplate' 
                      : 'Leggings';
        armors.forEach(a => { 
          const p = getArmorPart(a.name, slotName); 
          if (p) { add(a.name, 'name'); for (const x of p.perks) add(x.name, 'perk'); } 
        });
      } else if (activeModal === 'ring' || activeModal === 'infusion-ring') {
        rings.forEach(r => { add(r.name, 'name'); if (r.perkName) add(r.perkName, 'perk'); });
      } else if (activeModal === 'rune') {
        runes.forEach(r => { add(r.name, 'name'); if (r.perkName) add(r.perkName, 'perk'); });
      } else if (activeModal === 'blade') {
        blades.forEach(b => { add(b.name, 'name'); getPerkNames(b).forEach(p => add(p, 'perk')); });
      } else if (activeModal === 'handle') {
        handles.forEach(h => { add(h.name, 'name'); getPerkNames(h).forEach(p => add(p, 'perk')); });
      } else if (activeModal === 'glove') {
        gloves.forEach(g => { add(g.name, 'name'); getPerkNames(g).forEach(p => add(p, 'perk')); });
      } else if (activeModal === 'essence') {
        essences.forEach(e => { add(e.name, 'name'); getPerkNames(e).forEach(p => add(p, 'perk')); });
      }

      modalCandidates = out;
    }
  }

  $: {
    if (!modalSearch.trim() || !showSuggestions) {
      modalSuggestions = [];
    } else {
      const q = modalSearch.toLowerCase();
      modalSuggestions = modalCandidates.filter(c => c.label.toLowerCase().includes(q));
    }
  }

  $: {
    if (!modalSearch.trim()) {
      noExactResults = false;
    } else if (activeModal === 'race') {
      noExactResults = searchedRaces.length === 0;
    } else if (activeModal === 'guild') {
      noExactResults = searchedGuilds.length === 0;
    } else if (activeModal === 'ring' || activeModal === 'infusion-ring') {
      noExactResults = searchedRings.length === 0;
    } else if (activeModal === 'rune') {
      noExactResults = searchedRunes.length === 0;
    } else if (activeModal === 'blade') {
      noExactResults = searchedBlades.length === 0;
    } else if (activeModal === 'handle') {
      noExactResults = searchedHandles.length === 0;
    } else if (activeModal === 'glove') {
      noExactResults = searchedGloves.length === 0;
    } else if (activeModal === 'essence') {
      noExactResults = searchedEssences.length === 0;
    } else if (activeModal?.startsWith('armor-') || activeModal?.startsWith('infusion-')) {
      noExactResults = searchedArmorsForModal.length === 0;
    } else {
      noExactResults = false;
    }
  }

  $: {
    if (!modalSearch.trim() || !noExactResults || modalSearch.length < 2) {
      didYouMean = [];
    } else {
      const q = modalSearch.toLowerCase().trim();
      const maxAllowedScore = Math.max(1, Math.floor(q.length * 0.35));

      didYouMean = modalCandidates
        .map(c => ({ ...c, score: substringLevenshtein(q, c.label) }))
        .filter(c => c.score <= maxAllowedScore)
        .sort((a, b) => (a.score ?? 0) - (b.score ?? 0))
        .slice(0, 6);
    }
  }
  function filterAccessoryItems(items: any[], search: string) {
    const filtered = items.filter(item =>
      matchSearchReactive(item.name, item.perkName ? [item.perkName] : [], search) &&
      perkMatchesTags(item.perkName) &&
      itemMatchesStatFilter(item.stats as Record<string, number>, statFilter)
    )

    const scalings = weaponResult?.scalings ?? {}
    if ((statFilterSortMode === 'most-effective' || statFilterSortMode === 'brawny') && Object.keys(scalings).length > 0) {
      const brawnyAmt = Math.max(1, _brawnyPerkAmt)
      return [...filtered].sort((a, b) => {
        const sa = statFilterSortMode === 'brawny'
          ? computeArmorBrawnyEffectiveBoost(a.stats as Record<string,number>, scalings, brawnyAmt)
          : computeArmorEffectiveBoost(a.stats as Record<string,number>, scalings)
        const sb = statFilterSortMode === 'brawny'
          ? computeArmorBrawnyEffectiveBoost(b.stats as Record<string,number>, scalings, brawnyAmt)
          : computeArmorEffectiveBoost(b.stats as Record<string,number>, scalings)
        return sb - sa || a.name.localeCompare(b.name)
      })
    }

    return sortByStatFilter(
      filtered,
      (item, k) => item.stats?.[k] ?? 0,
      statFilter,
      statFilterSortMode as 'highest'|'lowest'|'alphabetical'
    )
  }
  $: searchedRaces = activeModal === 'race' ? races.filter(r => matchSearchReactive(r.name, [], modalSearch)) : []
  $: searchedGuilds = activeModal !== 'guild' ? [] : guilds.filter(g => {
    if (!matchSearchReactive(g.name, g.ranks.flatMap(r => (r.perks ?? []).map((p: any) => p.name)), modalSearch)) return false
    if (selectedTags.size === 0) return true
    return g.ranks.some(r => (r.perks ?? []).some((p: any) => perkMatchesTags(p.name)))
  })

  $: searchedRings = activeModal !== 'ring' && activeModal !== 'infusion-ring' ? [] : (void selectedTags, void statFilter, void statFilterSortMode, void weaponResult, void modalSearch, filterAccessoryItems(rings, modalSearch))
  $: searchedRunes = activeModal !== 'rune' ? [] : (void selectedTags, void statFilter, void statFilterSortMode, void weaponResult, void modalSearch, filterAccessoryItems(runes, modalSearch))

  function filterWeaponItems(items: any[], search: string) {
    const filtered = items.filter(item =>
      matchSearchReactive(
        item.name,
        getPerkNames(item),
        search
      ) &&
      anyPerkMatchesTags(getPerkNames(item)) &&
      weaponMatchesFilter(item)
    )

    return sortByAtkSpeed(
      sortByStatFilter(
        filtered,
        (item, k) => item[k] ?? item.stats?.[k] ?? 0,
        weaponStatFilter,
        weaponStatFilterSortMode
      ),
      weaponAtkSpeedSortMode
    )
  }

  const atkSpeedOf = (item: any) => item.attackSpeed ?? 1

  function sortByAtkSpeed(items: any[], mode: 'default' | 'highest' | 'lowest'): any[] {
    if (mode === 'default') return items
    return [...items].sort((a, b) =>
      mode === 'highest' ? atkSpeedOf(b) - atkSpeedOf(a) : atkSpeedOf(a) - atkSpeedOf(b)
    )
  }

  $: searchedBlades   = activeModal !== 'blade'   ? [] : (void weaponStatFilter, void weaponAtkSpeedSortMode, void selectedTags, void modalSearch, filterWeaponItems(filteredBlades,   modalSearch))
  $: searchedHandles  = activeModal !== 'handle'  ? [] : (void weaponStatFilter, void weaponAtkSpeedSortMode, void selectedTags, void modalSearch, filterWeaponItems(filteredHandles,  modalSearch))
  $: searchedGloves   = activeModal !== 'glove'   ? [] : (void weaponStatFilter, void weaponAtkSpeedSortMode, void selectedTags, void modalSearch, filterWeaponItems(filteredGloves,   modalSearch))
  $: searchedEssences = activeModal !== 'essence' ? [] : (void weaponStatFilter, void weaponAtkSpeedSortMode, void selectedTags, void modalSearch, filterWeaponItems(filteredEssences, modalSearch))

  $: searchedArmorsForModal = (() => {
    void selectedTags; void statFilter; void statFilterSortMode; void weaponResult; void modalSearch;
    const slotName = activeModal === 'armor-helmet' || activeModal === 'infusion-helmet' ? 'Helmet' : activeModal === 'armor-chestplate' || activeModal === 'infusion-chestplate' ? 'Chestplate' : activeModal === 'armor-leggings' || activeModal === 'infusion-leggings' ? 'Leggings' : null;
    if (!slotName) return [];

    const filtered = armors.filter(a => {
      const part = getArmorPart(a.name, slotName as any);
      if (!part) return false;
      const names = part.perks.map(x => x.name);
      return matchSearchReactive(a.name, names, modalSearch) && names.some(n => perkMatchesTags(n)) && itemMatchesStatFilter(part.stats as Record<string, number>, statFilter);
    })

    const scalings = weaponResult?.scalings ?? {}
      if (statFilterSortMode === 'most-effective' && Object.keys(scalings).length > 0) {
        return [...filtered].sort((a, b) => {
          const pa = getArmorPart(a.name, slotName as any)
          const pb = getArmorPart(b.name, slotName as any)
          const sa = computeArmorEffectiveBoost(applyUpgrade(pa?.stats as StatMap ?? {}, UPGRADE_MAX, a.name === 'Steel Legion' || a.name === 'Prisoner'), scalings)
          const sb = computeArmorEffectiveBoost(applyUpgrade(pb?.stats as StatMap ?? {}, UPGRADE_MAX, b.name === 'Steel Legion' || b.name === 'Prisoner'), scalings)
          return sb - sa || a.name.localeCompare(b.name)
        })
      }

      if (statFilterSortMode === 'brawny') {
        const brawnyAmt = Math.max(1, _brawnyPerkAmt)
        return [...filtered].sort((a, b) => {
          const pa = getArmorPart(a.name, slotName as any)
          const pb = getArmorPart(b.name, slotName as any)
          const sa = computeArmorBrawnyEffectiveBoost(applyUpgrade(pa?.stats as StatMap ?? {}, UPGRADE_MAX, a.name === 'Steel Legion' || a.name === 'Prisoner'), scalings, brawnyAmt)
          const sb = computeArmorBrawnyEffectiveBoost(applyUpgrade(pb?.stats as StatMap ?? {}, UPGRADE_MAX, b.name === 'Steel Legion' || b.name === 'Prisoner'), scalings, brawnyAmt)
          return sb - sa || a.name.localeCompare(b.name)
        })
      }

    return sortByStatFilter(
      filtered,
      (a, k) => {
        const part = getArmorPart(a.name, slotName as any);
        return part?.stats?.[k] ?? 0;
      },
      statFilter,
      statFilterSortMode as 'highest'|'lowest'|'alphabetical'
    );
  })();

  $: searchedModalItems = activeModal ? (void selectedTags, void statFilter, void statFilterSortMode, void weaponResult, void modalSearch, void weaponStatFilter, void weaponAtkSpeedSortMode, void bladeFilterTier, void bladeFilterType, void handleFilterTier, void handleFilterType, void gloveFilterTier, void essenceFilterTier, modalItems(activeModal)) : [];

  function matchSearchReactive(name: string, perkNames: string[], query: string): boolean {
    if (!query.trim()) return true
    const q = query.toLowerCase()
    if (name.toLowerCase().includes(q)) return true
    return perkNames.some(p => p.toLowerCase().includes(q))
  }

  let bladeFilterTier = ''
  let bladeFilterType = ''
  let handleFilterTier = ''
  let handleFilterType = ''
  let gloveFilterTier = ''
  let gloveFilterType = ''
  let essenceFilterTier = ''

  let selectedTags: Set<string> = new Set()
  let statFilter: Map<string, 'include' | 'exclude'> = new Map()

function onStatFilterChange( e: CustomEvent<{ 
    filter: Map<string,'include'|'exclude'>
    sortMode:'highest'|'lowest'|'alphabetical'|'most-effective'|'brawny'
  }>
){
 statFilter =e.detail.filter
 statFilterSortMode =e.detail.sortMode
}

  function toggleTag(tag: string) {
    const newSet = new Set(selectedTags)
    if (newSet.has(tag)) newSet.delete(tag)
    else newSet.add(tag)
    selectedTags = newSet
  }

  function clearTags() {
    selectedTags = new Set()
  }

  function perkMatchesTags(perkName: string | undefined): boolean {
    if (selectedTags.size === 0) return true
    if (!perkName) return false
    const perk = getPerk(perkName)
    if (!perk) return false
    return [...selectedTags].every(t => perk.tags.includes(t))
  }

  function itemMatchesStatFilter(
    stats: Record<string, number>,
    sf: Map<string, 'include' | 'exclude'>
  ): boolean {

    if (sf.size === 0) return true

    for (const [key, state] of sf) {
      const isNeg = key.startsWith('neg:')

      const actualKey = isNeg
        ? key.slice(4)
        : key

      const val = stats[actualKey] ?? 0
      if (!isNeg) {

        if (state === 'include' && val <= 0) return false
        if (state === 'exclude' && val > 0) return false
      } else {
        if (state === 'include' && val >= 0) return false
        if (state === 'exclude' && val < 0) return false
      }
    }
    return true
  }
  function sortByStatFilter(
    items: any[],
    getStatVal: (item: any, key: string) => number,
    sf: Map<string, 'include' | 'exclude'>,
    mode: 'highest' | 'lowest' | 'alphabetical' = 'highest'
  ): any[] {
    if (sf.size === 0) return items;

    const includeKeys: string[] = [];
    const includeNegKeys: string[] = [];
    const excludeKeys: string[] = [];
    const excludeNegKeys: string[] = [];

    for (const [key, state] of sf) {
      const isNeg = key.startsWith('neg:');
      const actualKey = isNeg ? key.slice(4) : key;

      if (state === 'include') {
        if (isNeg) includeNegKeys.push(actualKey);
        else includeKeys.push(actualKey);
      } else {
        if (isNeg) excludeNegKeys.push(actualKey);
        else excludeKeys.push(actualKey);
      }
    }

    function score(item: any): number {
      let s = 0;
      for (const k of includeKeys)    s += getStatVal(item, k);
      for (const k of includeNegKeys) s -= getStatVal(item, k);
      for (const k of excludeKeys)    s -= getStatVal(item, k);
      for (const k of excludeNegKeys) s += getStatVal(item, k);
      return s;
    }

    return [...items].sort((a, b) => {
      const aScore = score(a);
      const bScore = score(b);
      if (mode === 'highest') {
        if (bScore !== aScore) return bScore - aScore;
        return a.name.localeCompare(b.name);
      }
      if (mode === 'lowest') {
        if (aScore !== bScore) return aScore - bScore;
        return a.name.localeCompare(b.name);
      }
      return a.name.localeCompare(b.name);
    });
  }

  function anyPerkMatchesTags(perkNames: string[]): boolean {
    if (selectedTags.size === 0) return true
    return perkNames.some(n => perkMatchesTags(n))
  }

  function tierFilter(items: any[], tierVar: string, typeVar?: string, typeKey?: string) {
    return items.filter(i =>
      (!tierVar || i.tier === Number(tierVar)) &&
      (!typeVar || !typeKey || i[typeKey] === typeVar)
    )
  }
  $: filteredBlades = activeModal === 'blade' ? tierFilter(blades, bladeFilterTier, bladeFilterType, 'bladeType') : []
  $: filteredHandles = activeModal === 'handle' ? tierFilter(handles, handleFilterTier, handleFilterType, 'handleType') : []
  $: filteredGloves = activeModal === 'glove' ? tierFilter(gloves, gloveFilterTier, gloveFilterType, 'gloveType') : []
  $: filteredEssences = activeModal === 'essence' ? tierFilter(essences, essenceFilterTier) : []
interface PerkDmgTypeBonusDef {
  perkName: string
  type: string
  amountPerStack: number
}

const PERK_DMG_TYPE_BONUS_DEFS: PerkDmgTypeBonusDef[] = [
  { perkName: 'Stone Weapon', type: 'earth', amountPerStack: 0.3 },
]

$: weaponEnchantDmgBonus = (() => {
  const bonus: Record<string, number> = {}
  for (const def of PERK_DMG_TYPE_BONUS_DEFS) {
    const amt = $result.perks[def.perkName] ?? 0
    if (amt <= 0) continue
    bonus[def.type] = Math.round(((bonus[def.type] ?? 0) + amt * def.amountPerStack) * 100) / 100
  }
  return bonus
})()

$: weaponDamageTypesWithBonus = (() => {
  if (!weaponResult) return {}
  const result: Record<string, number> = { ...weaponResult.damageTypes }
  for (const [k, v] of Object.entries(weaponEnchantDmgBonus)) {
    result[k] = Math.round(((result[k] ?? 0) + v) * 100) / 100
  }
  return result
})()

$: highestDamageType = pickHighestDmgType(Object.entries(weaponDamageTypesWithBonus))
 $: weaponResult = calcBuildWeapon($build)

  $: summaryWeaponLabel = weaponResult?.part1Name && weaponResult?.part2Name && weaponResult.finalWeaponType
    ? weaponResult.finalWeaponType : 'None'
  $: summaryWeaponSub = weaponResult ? [weaponResult.part1Name, weaponResult.part2Name].filter(Boolean).join(' + ') : ''

  function getDamageTypes(data: any): Record<string, number> {
    const dtKeys = ['true','physical','magic','fire','water','earth','air','hex','holy','summon']
    const result: Record<string, number> = {}
    for (const k of dtKeys) {
      // top-level key first, then .stats (blades/handles/gloves/essences store type keys in stats)
      const v = data?.[`${k}Type`] ?? data?.stats?.[`${k}Type`]
      if (v != null && v !== 0) result[k] = v
    }
    return result
  }

  $: part1DamageTypes = (() => {
    if (!weaponResult?.part1Name) return {}
    const data = isMonk ? getGlove(weaponResult.part1Name) : getBlade(weaponResult.part1Name)
    return getDamageTypes(data)
  })()

  $: part2DamageTypes = (() => {
    if (!weaponResult?.part2Name) return {}
    const data = isMonk ? getEssence(weaponResult.part2Name) : getHandle(weaponResult.part2Name)
    return getDamageTypes(data)
  })()

  function formatCD(base: number, cdr: CDRResult) {
    const effectiveBase = cdr.runeSetCD ?? base
    return `${Math.max(1, Math.floor(effectiveBase * cdr.runeCDR))}s`
  }

  interface EnchantInfo { name: string }
  interface DetailCard {
    title: string; label: string; description?: string
    stats: Record<string, number>
    perks: Array<{ name: string; amount: number; fromEnchant: boolean }>
    extras?: string[]
    enchants?: EnchantInfo[]
    isInfusion?: boolean
  }
  interface SlotGroup { main: DetailCard | null; infusion: DetailCard | null }

  function getEnchantInfos(slot: EnchantSlot): EnchantInfo[] {
    return $build.enchantments[slot].filter(Boolean).map(name => {
      const e = getEnchant(name)
      return e ? { name } : null
    }).filter((x): x is EnchantInfo => x !== null)
  }

  function buildSlotCard(title: string, label: string, description: string, baseStats: StatMap, basePerks: Record<string, number>, enchSlot: EnchantSlot, extras?: string[], upgradeLevel: number = 0): DetailCard {
    const enchNames = $build.enchantments[enchSlot]
    const slotResult = applyEnchantmentsToSlot(baseStats, basePerks, enchNames, upgradeLevel)
    const filteredStats: Record<string, number> = {}
    for (const [k, v] of Object.entries(slotResult.stats)) {
      const rounded = Math.round((v + Number.EPSILON) * 100) / 100
      if (rounded !== 0) filteredStats[k] = rounded
    }
    const perks = Object.entries(slotResult.perks).filter(([,v]) => v !== 0).map(([name, amount]) => ({
      name, amount: Math.round((amount + Number.EPSILON) * 100) / 100,
      fromEnchant: basePerks[name] == null
    }))
    return { title, label, description, stats: filteredStats, perks, extras, enchants: getEnchantInfos(enchSlot) }
  }

  function buildInfusionCard(title: string, label: string, description: string, baseStats: StatMap, basePerks: Record<string, number>): DetailCard {
    const inf = applyInfusion(baseStats, basePerks)
    const filteredStats: Record<string, number> = {}
    for (const [k, v] of Object.entries(inf.stats)) {
      const rounded = Math.round((v + Number.EPSILON) * 100) / 100
      if (rounded !== 0) filteredStats[k] = rounded
    }
    const perks = Object.entries(inf.perks).filter(([,v]) => v !== 0).map(([name, amount]) => ({
      name, amount: Math.round((amount + Number.EPSILON) * 100) / 100, fromEnchant: false
    }))
    return { title, label, description, stats: filteredStats, perks, isInfusion: true }
  }

  function buildEnchantLabel(baseName: string, enchSlot: EnchantSlot): string {
    const enchNames = $build.enchantments[enchSlot].filter(Boolean)
    return enchNames.length > 0 ? `${enchNames.join(' ')} ${baseName}` : baseName
  }

  $: identityCards = (() => {
    const cards: DetailCard[] = []
    const race = getRace($build.race)
    if (race) cards.push({ title: 'Race', label: race.name, description: race.passive, stats: (race.statModifiers ?? {}) as Record<string, number>, perks: [] })
    const guild = getGuild($build.guild)
    const rank = guild?.ranks.find(r => r.rank === $build.guildRank)
    if (guild && rank) cards.push({ title: 'Guild', label: `${guild.name} R${rank.rank}`, description: '', stats: (rank.stats ?? {}) as Record<string, number>, perks: (rank.perks ?? []).map(p => ({ ...p, fromEnchant: false })) })
    return cards
  })()

  $: slotGroups = (() => {
    const groups: SlotGroup[] = []
    const armorSlots: Array<[string, 'Helmet'|'Chestplate'|'Leggings', EnchantSlot, string, string, number]> = [
      [$build.helmet, 'Helmet', 'helmet', $build.infusionHelmet, 'Helmet', $build.upgradeHelmet ?? 0],
      [$build.chestplate, 'Chestplate', 'chestplate', $build.infusionChestplate, 'Chestplate', $build.upgradeChestplate ?? 0],
      [$build.leggings, 'Leggings', 'leggings', $build.infusionLeggings, 'Leggings', $build.upgradeLeggings ?? 0],
    ]
    for (const [armorName, partType, enchSlot, infName, , upgradeLevel] of armorSlots) {
      const part = armorName ? getArmorPart(armorName, partType as any) : null
      const ip = infName ? getArmorPart(infName, partType as any) : null
      if (part || ip) {
        const bp: Record<string, number> = {}
        for (const p of part?.perks ?? []) bp[p.name] = (bp[p.name] ?? 0) + p.amount
        const main = part ? buildSlotCard(partType, buildEnchantLabel(armorName, enchSlot), part.description, part.stats as StatMap, bp, enchSlot, undefined, upgradeLevel) : null
        let infusion: DetailCard | null = null
        if (ip) {
          const ibp: Record<string, number> = {}
          for (const p of ip.perks) ibp[p.name] = (ibp[p.name] ?? 0) + p.amount
          infusion = buildInfusionCard(`Infusion ${partType}`, infName, ip.description, ip.stats as StatMap, ibp)
        }
        groups.push({ main, infusion })
      }
    }
    if ($build.ring) {
      const ring = getRing($build.ring)
      const ir = $build.infusionRing ? getRing($build.infusionRing) : null
      if (ring || ir) {
        const bp: Record<string, number> = ring?.perkName ? { [ring.perkName]: ring.perkAmount ?? 1 } : {}
        const main = ring ? buildSlotCard('Ring', buildEnchantLabel(ring.name, 'ring'), ring.description, ring.stats, bp, 'ring', undefined, $build.upgradeRing ?? 0) : null
        let infusion: DetailCard | null = null
        if (ir) {
          const ibp: Record<string, number> = ir.perkName ? { [ir.perkName]: ir.perkAmount ?? 1 } : {}
          infusion = buildInfusionCard('Infusion Ring', $build.infusionRing, ir.description, ir.stats, ibp)
        }
        groups.push({ main, infusion })
      }
    }
    if ($build.rune) {
      const rune = getRune($build.rune)
      if (rune) {
        const bp: Record<string, number> = rune.perkName ? { [rune.perkName]: rune.perkAmount ?? 1 } : {}
        const cdExtras = rune.name === 'Foot Dive Rune'
          ? [`CD: ${effRuneCd}s (${$build.footDiveHit ? 'hit' : 'miss'})`]
          : (hasRuneCDR ? [`Base CD: ${effRuneCd}s ? ${formatCD(effRuneCd, cdr)}`] : [`Cooldown: ${effRuneCd}s`])
        groups.push({ main: buildSlotCard('Rune', buildEnchantLabel(rune.name, 'rune'), rune.description, rune.stats, bp, 'rune', cdExtras, $build.upgradeRune ?? 0), infusion: null })
      }
    }
    return groups
  })()

  $: hasDetails = identityCards.length > 0 || slotGroups.length > 0

  function formatDmgTypeLabel(key: string): string { return key.charAt(0).toUpperCase() + key.slice(1) + ' Type' }
  function formatScalingLabel(key: string): string { return key.charAt(0).toUpperCase() + key.slice(1) + ' Scaling' }
  function fmtScaling(v: number): string {
    const r = Math.round(v * 10000) / 10000
    return String(r)
  }

  $: part1Label = isMonk ? 'Glove' : 'Blade'
  $: part2Label = isMonk ? 'Essence' : 'Handle'
  $: sgPart1Name = isMonk ? ($build.monkGlove || `No ${part1Label.toLowerCase()}`) : ($build.weaponBlade || 'No blade')
  $: sgPart2Name = isMonk ? ($build.monkEssence || `No ${part2Label.toLowerCase()}`) : ($build.weaponHandle || 'No handle')
  $: sgPart1Empty = isMonk ? !$build.monkGlove : !$build.weaponBlade
  $: sgPart2Empty = isMonk ? !$build.monkEssence : !$build.weaponHandle

  let tooltip = { visible: false, text: '', x: 0, y: 0 }
  function onEnchantMove(e: MouseEvent, name: string) {
    const text = getEnchantTooltipText(name)
    tooltip = text ? { visible: true, text, x: e.clientX + 14, y: e.clientY - 10 } : { ...tooltip, visible: false }
  }
  function onEnchantLeave() { tooltip = { ...tooltip, visible: false } }

  function applySuggestion(label: string, type: 'name' | 'perk') {
    if (type === 'name') {
      if (activeModal === 'race') {
        build.update(s => ({...s, race: label})); closeModal()
      } else if (activeModal === 'guild') {
        const g = guilds.find(g => g.name === label)
        if (g) setGuild(label, $build.guild === label ? $build.guildRank : 3)
        closeModal()
      } else if (activeModal === 'armor-helmet') {
        build.update(s => ({...s, helmet: label})); closeModal()
      } else if (activeModal === 'armor-chestplate') {
        build.update(s => ({...s, chestplate: label})); closeModal()
      } else if (activeModal === 'armor-leggings') {
        build.update(s => ({...s, leggings: label})); closeModal()
      } else if (activeModal === 'infusion-helmet') {
        build.update(s => ({...s, infusionHelmet: label})); closeModal()
      } else if (activeModal === 'infusion-chestplate') {
        build.update(s => ({...s, infusionChestplate: label})); closeModal()
      } else if (activeModal === 'infusion-leggings') {
        build.update(s => ({...s, infusionLeggings: label})); closeModal()
      } else if (activeModal === 'ring') {
        build.update(s => ({...s, ring: label})); closeModal()
      } else if (activeModal === 'infusion-ring') {
        build.update(s => ({...s, infusionRing: label})); closeModal()
      } else if (activeModal === 'rune') {
        build.update(s => ({...s, rune: label})); closeModal()
      } else if (activeModal === 'blade') {
        build.update(s => ({...s, weaponBlade: label})); closeModal()
      } else if (activeModal === 'handle') {
        build.update(s => ({...s, weaponHandle: label})); closeModal()
      } else if (activeModal === 'glove') {
        build.update(s => ({...s, monkGlove: label})); closeModal()
      } else if (activeModal === 'essence') {
        build.update(s => ({...s, monkEssence: label})); closeModal()
      }
    } else {
      modalSearch = label
      showSuggestions = false
    }
  }

  function onSearchFocus() { showSuggestions = true }
  function onSearchBlur() { setTimeout(() => { showSuggestions = false }, SEARCH_BLUR_DELAY_MS) }

  $: searchProps = {
    close: closeModal,
    showSuggestions, modalSuggestions, noExactResults, didYouMean,
    onFocus: onSearchFocus, onBlur: onSearchBlur,
    onSelect: (e: CustomEvent<{label: string; type: 'name' | 'perk'}>) => applySuggestion(e.detail.label, e.detail.type),
    selectedTags, toggleTag, clearTags,
  }

  function modalItems(type: string): any[] {
    switch (type) {
      case 'race': return searchedRaces
      case 'guild': return searchedGuilds
      case 'blade': return searchedBlades
      case 'handle': return searchedHandles
      case 'glove': return searchedGloves
      case 'essence': return searchedEssences
      case 'ring': case 'infusion-ring': return searchedRings
      case 'rune': return searchedRunes
      default: return searchedArmorsForModal
    }
  }
  function modalTypeOptions(type: string): string[] {
    switch (type) {
      case 'blade': return ['Small Blade', 'Medium Blade', 'Heavy Blade', 'Hammer Head']
      case 'handle': return ['Medium Handle', 'Long Handle', 'Pole']
      default: return []
    }
  }
  function modalTierVal(type: string): string {
    switch (type) {
      case 'blade': return bladeFilterTier
      case 'handle': return handleFilterTier
      case 'glove': return gloveFilterTier
      case 'essence': return essenceFilterTier
      default: return ''
    }
  }
  function modalTypeVal(type: string): string {
    switch (type) {
      case 'blade': return bladeFilterType
      case 'handle': return handleFilterType
      default: return ''
    }
  }
  function handleTierChange(val: string) {
    switch (activeModal) {
      case 'blade': bladeFilterTier = val; break
      case 'handle': handleFilterTier = val; break
      case 'glove': gloveFilterTier = val; break
      case 'essence': essenceFilterTier = val; break
    }
  }
  function handleTypeChange(val: string) {
    switch (activeModal) {
      case 'blade': bladeFilterType = val; break
      case 'handle': handleFilterType = val; break
    }
  }

  function onKeydown(e: KeyboardEvent) {
    if (e.key === 'Escape') {
      if (activeModal) closeModal()
      else if (selectedArmorSlot) selectedArmorSlot = null
      else if (selectedRing) selectedRing = null
      else if (swapMode) exitSwapMode()
      else if (inlineEnchantSlot) inlineEnchantSlot = null
    }
  }


  function getSlotHasItem(slot: EnchantSlot): boolean {
    const s = $build
    if (slot === 'helmet') return !!s.helmet
    if (slot === 'chestplate') return !!s.chestplate
    if (slot === 'leggings') return !!s.leggings
    if (slot === 'ring') return !!s.ring
    if (slot === 'rune') return !!s.rune
    return false
  }

  $: _waScalings = weaponResult?.baseScalings ?? {} as Record<string, number>
  $: _waStats = weaponResult?.stats ?? {} as Record<string, number>
  $: _waWeaponTypes = [...new Set([weaponResult?.weaponType, weaponResult?.finalWeaponType].filter((t): t is string => !!t))]
  $: _waBlade = $build.weaponBlade
  $: _waHandle = $build.weaponHandle

  $: availableWeaponArts = (() => {
    const validWAs = WEAPON_ARTS.filter(wa =>
      checkWA(wa, _waScalings, _waStats, _waWeaponTypes, isMonk, _waBlade, _waHandle)
    )
    const activeReplacements = new Set(
      validWAs.map(wa => wa.replaces).filter(Boolean)
    )
    return validWAs.filter(wa => !activeReplacements.has(wa.name))
  })()

  $: if (waHydrated) {
    const _inAvail = availableWeaponArts.some(wa => wa.name === $build.selectedWeaponArt)
    if (!_inAvail && availableWeaponArts.length > 0) {
      build.update(s => ({ ...s, selectedWeaponArt: availableWeaponArts[0].name }))
    }
  }

  $: waAvailable = checkWA(selectedWA, _waScalings, _waStats, _waWeaponTypes, isMonk, _waBlade, _waHandle)
  $: waReq = selectedWA.requirements

  $: waUnmetReqs = getUnmetReqs(selectedWA, _waScalings, _waStats, _waWeaponTypes, isMonk, _waBlade, _waHandle)

const DMG_TYPE_KEYS = new Set(['physicalType','magicType','fireType','waterType','earthType','airType','hexType','holyType','trueType','summonType'])
const SCALING_KEYS = new Set(['physicalScaling','magicScaling','fireScaling','waterScaling','earthScaling','airScaling','hexScaling','holyScaling','dexterityScaling','summonScaling'])

function splitWeaponStats(stats: Record<string, number> = {}) {
  const dmgTypes: [string, number][] = []
  const scalings: [string, number][] = []
  const boosts: [string, number][] = []

  for (const [k, v] of Object.entries(stats)) {
    if (!v) continue

    if (DMG_TYPE_KEYS.has(k)) {
      dmgTypes.push([k, v])
    } else if (SCALING_KEYS.has(k)) {
      scalings.push([k, v])
    } else {
      boosts.push([k, v])
    }
  }

  return { dmgTypes, scalings, boosts }
}

function prettyKey(key: string, suffix: string) {
  const base = key.replace(suffix, '')
  return base.charAt(0).toUpperCase() + base.slice(1)
}

$: waScalingParsed = (() => {
  const sc = selectedWA.scaling
  if (!sc || sc === 'Same as weapon' || sc === 'None') return null
  const re = /([\d.]+)\s*(Physical|Magic|Fire|Water|Earth|Air|Hex|Holy|True|Dex(?:terity)?|Summon)/gi
  const pills: Array<{ label: string; val: number }> = []
  let m: RegExpExecArray | null
  while ((m = re.exec(sc)) !== null) {
    const label = /dex/i.test(m[2]) ? 'Dexterity Scaling' : m[2].charAt(0).toUpperCase() + m[2].slice(1).toLowerCase() + ' Scaling'
    pills.push({ label, val: parseFloat(m[1]) })
  }
  return pills.length > 0 ? pills : null
})()

$: _appWaAvgTotal = (() => {
  if (!selectedWA.avgTotalHits || !selectedWA.baseDamage) return null
  const parts = selectedWA.baseDamage.split('+')
  const hitVals: number[] = []
  for (const part of parts) {
    if (/healing/i.test(part)) continue
    const nx = part.trim().match(/^([\d.]+)/)
    if (nx) hitVals.push(parseFloat(nx[1]))
  }
  if (hitVals.length === 0) return null
  const starsPerType = selectedWA.avgTotalHits / hitVals.length
  const rawTotal = hitVals.reduce((s, v) => s + v, 0) * starsPerType
  return {
    total: selectedWA.avgTotalHits,
    starsPerType: Math.round(starsPerType * 100) / 100,
    rawTotal: Math.round(rawTotal * 100) / 100,
  }
})()
</script>

  <svelte:window on:keydown={onKeydown} />

{#if tooltip.visible}
  <div class="enchant-tooltip" style="left:{tooltip.x}px;top:{tooltip.y}px">
    {#each tooltip.text.split('\n') as line}<p>{line}</p>{/each}
  </div>
{/if}

{#if activeModal === 'race'}
  <RaceModal close={closeModal} bind:modalSearch
    {showSuggestions} {modalSuggestions} {noExactResults} {didYouMean}
    onFocus={onSearchFocus} onBlur={onSearchBlur}
    onSelect={(e) => applySuggestion(e.detail.label, e.detail.type)} />
{:else if activeModal === 'guild'}
  <GuildModal bind:modalSearch {...searchProps} onChange={onStatFilterChange} />
{:else if activeModal === 'blade' || activeModal === 'handle' || activeModal === 'glove' || activeModal === 'essence'}
  <WeaponPartModal bind:modalSearch {...searchProps}
    modalType={activeModal}
    searchedItems={searchedModalItems}
    {weaponStatFilter}
    onWeaponStatFilterChange={e => weaponStatFilter = e.detail}
    tierFilterOptions={[1,2,3,4,5]}
    typeFilterOptions={modalTypeOptions(activeModal)}
    tierFilterValue={modalTierVal(activeModal)}
    typeFilterValue={modalTypeVal(activeModal)}
    onTierFilterChange={handleTierChange}
    onTypeFilterChange={handleTypeChange}
    atkSpeedSortMode={weaponAtkSpeedSortMode}
    onAtkSpeedSortMode={(mode) => weaponAtkSpeedSortMode = mode} />
{:else if activeModal}
  <AccessorySelectModal bind:modalSearch {...searchProps} onChange={onStatFilterChange}
    modalType={activeModal}
    searchedItems={searchedModalItems}
    showSortButtons={true}
    {weaponResult}
    bind:statFilterSortMode
    effectiveLabel={activeModal?.startsWith('infusion-') ? 'armor boost' : 'boost'}
    hideTags={activeModal === 'ring' || activeModal === 'infusion-ring' ? [] : undefined} />
{/if}



<div class="app">
  {#snippet statRow(k: string, v: number)}
  <div class="stat-row"><span>{formatLabel(k)}</span><span class="stat-val" class:neg={v < 0}>{formatStat(k, v)}</span></div>
  {/snippet}
  <AppHeader bind:activeAppTab on:switchTab={e => switchTab(e.detail)} />
  {#if activeAppTab === 'overview'}
    <div class="workspace" in:fade={{ duration: 200 }}>

      <div class="panel summary-panel">
        <div class="summary-title-row">
          <h3 class="panel-title summary-title">Build Summary</h3>
          <LevelBar protection={$result.stats.protection ?? 0} shield={$result.stats.shield ?? 0} hpThreshold={_dragonStateThreshold} />
        </div>
        <div class="summary-actions">
          <div class="drag-mode-toggle">
            <button class="drag-mode-btn" class:drag-mode-btn--active={dragMode === 'move'} on:click={() => dragMode = 'move'} title="Move: drag to empty slot moves the item">
              <i class="fa fa-arrows-alt"></i> Move
            </button>
            <button class="drag-mode-btn" class:drag-mode-btn--active={dragMode === 'clone'} on:click={() => dragMode = 'clone'} title="Clone: drag to empty slot copies the item">
              <i class="fa fa-clone"></i> Clone
            </button>
          </div>
          <Button variant="default" size="md" onclick={handleRandomBuild} disabled={false}>
            <i class="fa fa-random"></i> Random
          </Button>
          <Button variant="default" size="md" onclick={handleClearBuild} disabled={false}>
            <i class="fa fa-trash"></i> Clear all
          </Button>
          {#if _undoVisible}
            <Button variant="default" size="md" onclick={handleUndo} disabled={false}>
              <i class="fa fa-undo"></i> Undo
            </Button>
          {/if}
          <button class="share-summary-btn" on:click={exportSummaryGrid} title="Screenshot your build as an image">
            <i class="fa fa-camera" aria-hidden="true"></i> Screenshot
          </button>
        </div>
        <div class="summary-layout">
          <div class="left-column">
            <div class="summary-grid-wrap">
              <div class="summary-grid" class:sg-armor-dragging={isDraggingArmor} class:sg-ring-dragging={isDraggingRing}>
                <div class="sg-cell sg-weapon sg-span10 sg-clickable"
                  on:click={() => build.update(s => ({...s, shrineActive: !s.shrineActive}))}
                  role="button" tabindex="0"
                  on:keydown={e => e.key === 'Enter' && build.update(s => ({...s, shrineActive: !s.shrineActive}))}>
                  <div class="sg-weapon-inner">
                    <div class="sg-weapon-left">
                      <span class="sg-label">{isMonk ? 'Monk Weapon Type' : 'Weapon Type'}</span>
                      <span class="sg-value">{summaryWeaponLabel}</span>
                      {#if summaryWeaponSub}<span class="sg-sub">{summaryWeaponSub}</span>{/if}
                      {#if weaponResult?.attackSpeed != null && weaponResult.part1Name && weaponResult.part2Name}
                        <Badge color="#fbbf24" size="sm">{weaponResult.attackSpeed}x spd</Badge>
                      {/if}
                    </div>
                    <div class="shrine-inline">
                      <div class="shrine-btn-inline" class:shrine-btn-inline--active={shrineActive}>
                        <span class="shrine-icon-sm"><i class="fa fa-balance-scale" aria-hidden="true"></i></span>
                        <span class="shrine-label-sm">Shrine</span>
                        <span class="shrine-state-sm">{shrineActive ? 'ON' : 'OFF'}</span>
                      </div>
                      {#if shrineActive}
                        <span class="shrine-hint-sm">T1×3.0 · T2×1.7 · T3×1.4 · T4×1.1 · T5×1.0</span>
                      {/if}
                    </div>
                  </div>
                </div>

                <!-- Row 1: Inf Helmet | Helmet | Blade/Glove | Handle/Essence -->
                <div class="sg-cell sg-infusion sg-span2 sg-clickable" class:sg-empty={!$build.infusionHelmet}
                  class:sg-drop-target={dragOverArmorSlot === 'infusionHelmet'}
                  class:sg-selected={selectedArmorSlot === 'infusionHelmet'}
                  class:sg-valid-target={armorValidTargets?.has('infusionHelmet')}
                  class:sg-clone-target={armorCloneTargets?.has('infusionHelmet')}
                  data-slot="infusionHelmet"
                  role="button" tabindex="0"
                  on:click={() => { if (gridJustDropped) return; selectedArmorSlot ? onArmorTap('infusionHelmet') : openModal('infusion-helmet') }}
                  on:keydown={e => e.key === 'Enter' && (selectedArmorSlot ? onArmorTap('infusionHelmet') : openModal('infusion-helmet'))}
                  on:mousedown={e => handleGridMouseDown(e, 'infusionHelmet', 'armor')}
                  on:touchstart={e => handleGridTouchStart(e, 'infusionHelmet', 'armor')}>
                  <span class="sg-label">Inf. Helmet</span>
                  <span class="sg-value">{$build.infusionHelmet || 'No infused helmet'}</span>
                  {#if $build.infusionHelmet}
                    <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, infusionHelmet: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                  {/if}
                </div>
                <div class="sg-cell sg-armor sg-span2 sg-clickable" class:sg-empty={!$build.helmet}
                  class:sg-drop-target={dragOverArmorSlot === 'helmet'}
                  class:sg-selected={selectedArmorSlot === 'helmet'}
                  class:sg-valid-target={armorValidTargets?.has('helmet')}
                  class:sg-clone-target={armorCloneTargets?.has('helmet')}
                  data-slot="helmet"
                  role="button" tabindex="0"
                  on:click={() => { if (gridJustDropped) return; selectedArmorSlot ? onArmorTap('helmet') : openModal('armor-helmet') }}
                  on:keydown={e => e.key === 'Enter' && (selectedArmorSlot ? onArmorTap('helmet') : openModal('armor-helmet'))}
                  on:mousedown={e => handleGridMouseDown(e, 'helmet', 'armor')}
                  on:touchstart={e => handleGridTouchStart(e, 'helmet', 'armor')}>
                    <span class="sg-label">Helmet</span>
                    <span class="sg-value">{$build.helmet || 'No helmet'}</span>
                    {#if $build.helmet && hasEnchants('helmet')}
                      <span class="sg-ench">{$build.enchantments.helmet.filter(Boolean).join(' · ')}</span>
                    {/if}
                    {#if $build.helmet}
                      <button class="sg-upgrade-btn"
                        class:sg-upgrade-btn--maxed={$build.upgradeHelmet === 5}
                        on:click|stopPropagation={() => toggleUpgrade('upgradeHelmet')}
                        title="Cycle upgrade (+{$build.upgradeHelmet} ? +{($build.upgradeHelmet + 1) % 6})">
                        +{$build.upgradeHelmet}
                      </button>
                      <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, helmet: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                      <button class="sg-ench-btn" class:sg-ench-btn--active={inlineEnchantSlot === 'helmet' || swapMode === 'helmet'}
                        class:sg-ench-btn--swap-source={swapMode === 'helmet'}
                        class:sg-ench-btn--swap-target={swapMode && swapMode !== 'helmet'}
                        on:click|stopPropagation={() => handleEnchantButtonClick('helmet')} title="Enchant"><i class="fa fa-magic" aria-hidden="true"></i></button>
                    {/if}
                </div>
                <div class="sg-cell sg-span3 sg-clickable"
                  class:sg-blade={!isMonk} class:sg-monk-glove={isMonk} class:sg-empty={sgPart1Empty}
                  role="button" tabindex="0"
                  on:click={() => openModal(isMonk ? 'glove' : 'blade')}
                  on:keydown={e => e.key === 'Enter' && openModal(isMonk ? 'glove' : 'blade')}>
                  <span class="sg-label">{part1Label}</span>
                  <span class="sg-value">{sgPart1Name}</span>
                  {#if weaponResult?.part1Type}<span class="sg-sub">{weaponResult.part1Type}</span>{/if}
                </div>
                <div class="sg-cell sg-span3 sg-clickable"
                  class:sg-handle={!isMonk} class:sg-monk-essence={isMonk} class:sg-empty={sgPart2Empty}
                  role="button" tabindex="0"
                  on:click={() => openModal(isMonk ? 'essence' : 'handle')}
                  on:keydown={e => e.key === 'Enter' && openModal(isMonk ? 'essence' : 'handle')}>
                  <span class="sg-label">{part2Label}</span>
                  <span class="sg-value">{sgPart2Name}</span>
                  {#if weaponResult?.part2Type}<span class="sg-sub">{weaponResult.part2Type}</span>{/if}
                </div>

                <!-- Row 2: Inf Chest | Chest | Inf Ring | Ring | Race -->
                <div class="sg-cell sg-infusion sg-span2 sg-clickable" class:sg-empty={!$build.infusionChestplate}
                  class:sg-drop-target={dragOverArmorSlot === 'infusionChestplate'}
                  class:sg-selected={selectedArmorSlot === 'infusionChestplate'}
                  class:sg-valid-target={armorValidTargets?.has('infusionChestplate')}
                  class:sg-clone-target={armorCloneTargets?.has('infusionChestplate')}
                  data-slot="infusionChestplate"
                  role="button" tabindex="0"
                  on:click={() => { if (gridJustDropped) return; selectedArmorSlot ? onArmorTap('infusionChestplate') : openModal('infusion-chestplate') }}
                  on:keydown={e => e.key === 'Enter' && (selectedArmorSlot ? onArmorTap('infusionChestplate') : openModal('infusion-chestplate'))}
                  on:mousedown={e => handleGridMouseDown(e, 'infusionChestplate', 'armor')}
                  on:touchstart={e => handleGridTouchStart(e, 'infusionChestplate', 'armor')}>
                  <span class="sg-label">Inf. Chestplate</span>
                  <span class="sg-value">{$build.infusionChestplate || 'No infused chestplate'}</span>
                  {#if $build.infusionChestplate}
                    <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, infusionChestplate: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                  {/if}
                </div>
                <div class="sg-cell sg-armor sg-span2 sg-clickable" class:sg-empty={!$build.chestplate}
                  class:sg-drop-target={dragOverArmorSlot === 'chestplate'}
                  class:sg-selected={selectedArmorSlot === 'chestplate'}
                  class:sg-valid-target={armorValidTargets?.has('chestplate')}
                  class:sg-clone-target={armorCloneTargets?.has('chestplate')}
                  data-slot="chestplate"
                  role="button" tabindex="0"
                  on:click={() => { if (gridJustDropped) return; selectedArmorSlot ? onArmorTap('chestplate') : openModal('armor-chestplate') }}
                  on:keydown={e => e.key === 'Enter' && (selectedArmorSlot ? onArmorTap('chestplate') : openModal('armor-chestplate'))}
                  on:mousedown={e => handleGridMouseDown(e, 'chestplate', 'armor')}
                  on:touchstart={e => handleGridTouchStart(e, 'chestplate', 'armor')}>
                  <span class="sg-label">Chestplate</span>
                  <span class="sg-value">{$build.chestplate || 'No chestplate'}</span>
                  {#if $build.chestplate && hasEnchants('chestplate')}
                    <span class="sg-ench">{$build.enchantments.chestplate.filter(Boolean).join(' · ')}</span>
                  {/if}
                  {#if $build.chestplate}
                    <button class="sg-upgrade-btn"
                      class:sg-upgrade-btn--maxed={$build.upgradeChestplate === 5}
                      on:click|stopPropagation={() => toggleUpgrade('upgradeChestplate')}
                      title="Cycle upgrade (+{$build.upgradeChestplate} ? +{($build.upgradeChestplate + 1) % 6})">
                      +{$build.upgradeChestplate}
                    </button>
                    <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, chestplate: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                    <button class="sg-ench-btn" class:sg-ench-btn--active={inlineEnchantSlot === 'chestplate' || swapMode === 'chestplate'}
                      class:sg-ench-btn--swap-source={swapMode === 'chestplate'}
                      class:sg-ench-btn--swap-target={swapMode && swapMode !== 'chestplate'}
                      on:click|stopPropagation={() => handleEnchantButtonClick('chestplate')} title="Enchant"><i class="fa fa-magic" aria-hidden="true"></i></button>
                  {/if}
                </div>
                <div class="sg-cell sg-infusion sg-span2 sg-clickable" class:sg-empty={!$build.infusionRing}
                  class:sg-drop-target={dragOverRing === 'infusionRing'}
                  class:sg-selected={selectedRing === 'infusionRing'}
                  class:sg-valid-target={ringValidTargets?.has('infusionRing') && !ringCloneTargets?.has('infusionRing')}
                  class:sg-clone-target={ringCloneTargets?.has('infusionRing')}
                  data-slot="infusionRing"
                  role="button" tabindex="0"
                  on:click={() => { if (gridJustDropped) return; selectedRing ? onRingTap('infusionRing') : openModal('infusion-ring') }}
                  on:keydown={e => e.key === 'Enter' && (selectedRing ? onRingTap('infusionRing') : openModal('infusion-ring'))}
                  on:mousedown={e => handleGridMouseDown(e, 'infusionRing', 'ring')}
                  on:touchstart={e => handleGridTouchStart(e, 'infusionRing', 'ring')}>
                  <span class="sg-label">Inf. Ring</span>
                  <span class="sg-value">{$build.infusionRing || 'No infused ring'}</span>
                  {#if $build.infusionRing}
                    <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, infusionRing: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                  {/if}
                </div>
                <div class="sg-cell sg-item sg-span2 sg-clickable" class:sg-empty={!$build.ring}
                  class:sg-drop-target={dragOverRing === 'ring'}
                  class:sg-selected={selectedRing === 'ring'}
                  class:sg-valid-target={ringValidTargets?.has('ring') && !ringCloneTargets?.has('ring')}
                  class:sg-clone-target={ringCloneTargets?.has('ring')}
                  data-slot="ring"
                  role="button" tabindex="0"
                  on:click={() => { if (gridJustDropped) return; selectedRing ? onRingTap('ring') : openModal('ring') }}
                  on:keydown={e => e.key === 'Enter' && (selectedRing ? onRingTap('ring') : openModal('ring'))}
                  on:mousedown={e => handleGridMouseDown(e, 'ring', 'ring')}
                  on:touchstart={e => handleGridTouchStart(e, 'ring', 'ring')}>
                  <span class="sg-label">Ring</span>  
                  <span class="sg-value">{$build.ring || 'No ring'}</span>
                  {#if $build.ring && hasEnchants('ring')}
                    <span class="sg-ench">{$build.enchantments.ring.filter(Boolean).join(' · ')}</span>
                  {/if}
                  {#if $build.ring}
                    <button class="sg-upgrade-btn"
                      class:sg-upgrade-btn--maxed={$build.upgradeRing === 5}
                      on:click|stopPropagation={() => toggleUpgrade('upgradeRing')}
                      title="Cycle upgrade (+{$build.upgradeRing} ? +{($build.upgradeRing + 1) % 6})">
                      +{$build.upgradeRing}
                    </button>
                    <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, ring: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                    <button class="sg-ench-btn" class:sg-ench-btn--active={inlineEnchantSlot === 'ring' || swapMode === 'ring'}
                      class:sg-ench-btn--swap-source={swapMode === 'ring'}
                      class:sg-ench-btn--swap-target={swapMode && swapMode !== 'ring'}
                      on:click|stopPropagation={() => handleEnchantButtonClick('ring')} title="Enchant"><i class="fa fa-magic" aria-hidden="true"></i></button>
                  {/if}
                </div>
                <button class="sg-cell sg-race sg-span2 sg-clickable" on:click={() => openModal('race')}>
                  <span class="sg-label">Race</span>
                  <span class="sg-value">{$build.race || '—'}</span>
                  {#if $build.race}
                    {@const race = getRace($build.race)}
                    {#if race?.passive}
                      <span class="sg-sub">{race.passive}</span>
                    {/if}
                  {/if}
                </button>

                <!-- Row 3: Inf Legs | Legs | — | Rune | Guild -->
                <div class="sg-cell sg-infusion sg-span2 sg-clickable" class:sg-empty={!$build.infusionLeggings}
                  class:sg-drop-target={dragOverArmorSlot === 'infusionLeggings'}
                  class:sg-selected={selectedArmorSlot === 'infusionLeggings'}
                  class:sg-valid-target={armorValidTargets?.has('infusionLeggings')}
                  class:sg-clone-target={armorCloneTargets?.has('infusionLeggings')}
                  data-slot="infusionLeggings"
                  role="button" tabindex="0"
                  on:click={() => { if (gridJustDropped) return; selectedArmorSlot ? onArmorTap('infusionLeggings') : openModal('infusion-leggings') }}
                  on:keydown={e => e.key === 'Enter' && (selectedArmorSlot ? onArmorTap('infusionLeggings') : openModal('infusion-leggings'))}
                  on:mousedown={e => handleGridMouseDown(e, 'infusionLeggings', 'armor')}
                  on:touchstart={e => handleGridTouchStart(e, 'infusionLeggings', 'armor')}>
                  <span class="sg-label">Inf. Leggings</span>
                  <span class="sg-value">{$build.infusionLeggings || 'No infused leggings'}</span>
                  {#if $build.infusionLeggings}
                    <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, infusionLeggings: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                  {/if}
                </div>
                <div class="sg-cell sg-armor sg-span2 sg-clickable" class:sg-empty={!$build.leggings}
                  class:sg-drop-target={dragOverArmorSlot === 'leggings'}
                  class:sg-selected={selectedArmorSlot === 'leggings'}
                  class:sg-valid-target={armorValidTargets?.has('leggings')}
                  class:sg-clone-target={armorCloneTargets?.has('leggings')}
                  data-slot="leggings"
                  role="button" tabindex="0"
                  on:click={() => { if (gridJustDropped) return; selectedArmorSlot ? onArmorTap('leggings') : openModal('armor-leggings') }}
                  on:keydown={e => e.key === 'Enter' && (selectedArmorSlot ? onArmorTap('leggings') : openModal('armor-leggings'))}
                  on:mousedown={e => handleGridMouseDown(e, 'leggings', 'armor')}
                  on:touchstart={e => handleGridTouchStart(e, 'leggings', 'armor')}>
                  <span class="sg-label">Leggings</span>
                  <span class="sg-value">{$build.leggings || 'No leggings'}</span>
                  {#if $build.leggings && hasEnchants('leggings')}
                    <span class="sg-ench">{$build.enchantments.leggings.filter(Boolean).join(' · ')}</span>
                  {/if}
                  {#if $build.leggings}
                    <button class="sg-upgrade-btn"
                      class:sg-upgrade-btn--maxed={$build.upgradeLeggings === 5}
                      on:click|stopPropagation={() => toggleUpgrade('upgradeLeggings')}
                      title="Cycle upgrade (+{$build.upgradeLeggings} ? +{($build.upgradeLeggings + 1) % 6})">
                      +{$build.upgradeLeggings}
                    </button>
                    <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, leggings: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                    <button class="sg-ench-btn" class:sg-ench-btn--active={inlineEnchantSlot === 'leggings' || swapMode === 'leggings'}
                      class:sg-ench-btn--swap-source={swapMode === 'leggings'}
                      class:sg-ench-btn--swap-target={swapMode && swapMode !== 'leggings'}
                      on:click|stopPropagation={() => handleEnchantButtonClick('leggings')} title="Enchant"><i class="fa fa-magic" aria-hidden="true"></i></button>
                  {/if}
                </div>
                {#if isDraconic}
                  <div class="sg-cell sg-span2 sg-clickable sg-draconic-rune-cell" class:sg-empty={!selectedDraconicAbility}
                    role="button" tabindex="0"
                    on:click={cycleDraconicAbility}
                    on:keydown={e => e.key === 'Enter' && cycleDraconicAbility()}
                    title="Click to cycle the Draconic Ability — or select it directly in the panel below.">
                    <span class="sg-label">Draconic Rune</span>
                    <span class="sg-value">{selectedDraconicAbility?.label ?? 'Select ability'}</span>
                    {#if selectedDraconicAbility}
                      {#if selectedDracoHasCDR}
                        <span class="sg-cd-row">
                          <span class="sg-cd-base">{selectedDracoBaseCD}s</span>
                          <span class="sg-cd-arrow"><i class="fa fa-arrow-right" aria-hidden="true"></i></span>
                          <span class="sg-cd-final">{selectedDracoFinalCD}s</span>
                        </span>
                      {:else}
                        <span class="sg-sub">CD: {selectedDracoFinalCD}s</span>
                      {/if}
                    {:else}
                      <span class="sg-sub">Click to choose</span>
                    {/if}
                  </div>
                {:else}
                  <div class="sg-cell sg-infusion sg-span2 sg-empty">
                    <span class="sg-label">Inf. Rune</span>
                    <span class="sg-value">Coming soon</span>
                  </div>
                {/if}
                <div class="sg-cell sg-item sg-span2 sg-clickable" class:sg-empty={!$build.rune}
                  role="button" tabindex="0"
                  on:click={() => openModal('rune')}
                  on:keydown={e => e.key === 'Enter' && openModal('rune')}>
                  <span class="sg-label">Rune</span>
                  <span class="sg-value">{$build.rune || 'No rune'}</span>
                  {#if $build.rune && hasEnchants('rune')}
                    <span class="sg-ench">{$build.enchantments.rune.filter(Boolean).join(' · ')}</span>
                  {/if}
                  {#if $build.rune}
                  {@const rune = runes.find(r => r.name === $build.rune)}
                      {#if rune}
                        {#if rune.name === 'Foot Dive Rune'}
                          <span class="sg-cd-row">
                            <span class="sg-sub">CD:</span>
                            {#if hasRuneCDR}
                              <span class="sg-cd-base">{effRuneCd}s</span>
                              <span class="sg-cd-arrow"><i class="fa fa-arrow-right" aria-hidden="true"></i></span>
                            {/if}
                            <span class="sg-cd-final">{formatCD(effRuneCd, cdr)} ({$build.footDiveHit ? 'hit' : 'miss'})</span>
                          </span>
                          <span class="sg-hitmiss">
                            <button class="sg-hm-btn" class:sg-hm-btn--active={$build.footDiveHit}
                              on:click|stopPropagation={() => build.update(s => ({...s, footDiveHit: true}))}>Hit</button>
                            <button class="sg-hm-btn" class:sg-hm-btn--active={!$build.footDiveHit}
                              on:click|stopPropagation={() => build.update(s => ({...s, footDiveHit: false}))}>Miss</button>
                          </span>
                        {:else if hasRuneCDR}
                          <span class="sg-cd-row">
                            <span class="sg-sub">CD:</span>
                            <span class="sg-cd-base">{effRuneCd}s</span>
                            <span class="sg-cd-arrow"><i class="fa fa-arrow-right" aria-hidden="true"></i></span>
                            <span class="sg-cd-final">{formatCD(effRuneCd, cdr)}</span>
                          </span>
                        {:else}
                          <span class="sg-sub">CD: {effRuneCd}s</span>
                        {/if}
                      {/if}
                    <button class="sg-upgrade-btn"
                      class:sg-upgrade-btn--maxed={$build.upgradeRune === 5}
                      on:click|stopPropagation={() => toggleUpgrade('upgradeRune')}
                      title="Cycle upgrade (+{$build.upgradeRune} ? +{($build.upgradeRune + 1) % 6})">
                      +{$build.upgradeRune}
                    </button>
                    <button class="sg-clear" on:click|stopPropagation={() => build.update(s => ({...s, rune: ''}))} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                    <button class="sg-ench-btn" class:sg-ench-btn--active={inlineEnchantSlot === 'rune' || swapMode === 'rune'}
                      class:sg-ench-btn--swap-source={swapMode === 'rune'}
                      class:sg-ench-btn--swap-target={swapMode && swapMode !== 'rune'}
                      on:click|stopPropagation={() => handleEnchantButtonClick('rune')} title="Enchant"><i class="fa fa-magic" aria-hidden="true"></i></button>
                  {/if}
                </div>
                <div class="sg-cell sg-guild sg-span2 sg-clickable" class:sg-empty={!$build.guild}
                  role="button" tabindex="0"
                  on:click={() => openModal('guild')}
                  on:keydown={e => e.key === 'Enter' && openModal('guild')}>
                  <span class="sg-label">Guild</span>
                  <span class="sg-value">{$build.guild || '—'}</span>
                  {#if $build.guild}<span class="sg-sub">Rank {$build.guildRank}</span>{/if}
                  {#if $build.guild}
                    <button class="sg-clear" on:click|stopPropagation={() => setGuild('', 1)} title="Clear"><i class="fa fa-times" aria-hidden="true"></i></button>
                  {/if}
                </div>
              </div>
              {#if isDraconic && isDragonBlooded}
                <div class="sg-cell sg-span10 sg-draconic-row">
                  <div class="sg-draconic-header">
                    <span class="sg-label" style="color:var(--sum-accent)">Draconic Rune</span>
                    <span class="sg-draconic-hint">Select your dragon color</span>
                  </div>
                  <div class="sg-draconic-colors">
                    {#each DRACO_COLORS as dc}
                      <button class="draco-color-btn"
                        class:draco-color-btn--active={$build.draconicColor === dc.id}
                        style="--dc:{dc.color}"
                        on:click={() => build.update(s => ({ ...s, draconicColor: s.draconicColor === dc.id ? '' : dc.id }))}>
                        {dc.label}
                      </button>
                    {/each}
                  </div>
                </div>
              {/if}
            </div>
            {#if swapMode}
              <div class="swap-mode-banner">
                <span class="swap-mode-icon"><i class="fa fa-exchange" aria-hidden="true"></i></span>
                <span class="swap-mode-text">Swap Enchantments: <strong>{swapMode.charAt(0).toUpperCase() + swapMode.slice(1)}</strong>. Click the wand on another slot to swap</span>
                <button class="swap-mode-cancel" on:click={exitSwapMode}>Cancel</button>
              </div>
            {/if}
            {#if iepSlot}
              <div class="inline-enchant-panel">
                <div class="iep-header">
                  <span class="iep-title">Enchant: {iepSlot.charAt(0).toUpperCase() + iepSlot.slice(1)}</span>
                  <div class="iep-cat-row">
                    <button class="iep-cat-btn" class:iep-cat-btn--active={iepCat === 'unAscended'}
                      on:click={() => { if (iepCat !== 'unAscended') toggleEnchantCat(iepSlot) }}>
                      Unascended
                    </button>
                    <button class="iep-cat-btn iep-cat-btn--asc" class:iep-cat-btn--active={iepCat === 'Ascended'}
                      on:click={() => { if (iepCat !== 'Ascended') toggleEnchantCat(iepSlot) }}>
                      Ascended
                    </button>
                    {#if iepHasEnchants}
                      <Button variant="negative" size="sm" onclick={() => clearEnchants(iepSlot)} disabled={false}>
                        Clear
                      </Button>
                      <Button variant="info" size="sm" onclick={() => applyEnchantToAll(iepSlot)} disabled={false}>
                        Apply to all
                      </Button>
                    {/if}
                    {#if iepHasEnchants}
                      <Button variant="warning" size="sm" onclick={() => enterSwapMode()} disabled={false}>
                        Swap Equipment
                      </Button>
                    {/if}
                    <button class="iep-close-btn" on:click={() => inlineEnchantSlot = null}><i class="fa fa-times" aria-hidden="true"></i></button>
                  </div>
                </div>
                <div class="iep-slots">
                  <div class="iep-slot">
                    <span class="iep-slot-num">1</span>
                    <EnchantSelect
                      value={iepS0}
                      options={iepOpts0}
                      on:change={e => setEnchantment(iepSlot, 0, e.detail)}
                    />
                    {#if iepS0}
                      <button class="iep-slot-clear" title="Clear slot 1"
                        on:click={() => setEnchantment(iepSlot, 0, '')}><i class="fa fa-times" aria-hidden="true"></i></button>
                    {/if}
                  </div>
                  {#if iepS0 && !iepExcl}
                    {#if iepS1}
                      <button class="iep-swap-btn" title="Swap slot 1 ? slot 2"
                        on:click={() => swapEnchantIndices(iepSlot, 0, 1)}><i class="fa fa-exchange" aria-hidden="true"></i></button>
                    {/if}
                    <div class="iep-slot">
                      <span class="iep-slot-num">2</span>
                      <EnchantSelect
                        value={iepS1}
                        options={iepOpts1}
                        on:change={e => setEnchantment(iepSlot, 1, e.detail)}
                      />
                      {#if iepS1}
                        <button class="iep-slot-clear" title="Clear slot 2"
                          on:click={() => setEnchantment(iepSlot, 1, '')}><i class="fa fa-times" aria-hidden="true"></i></button>
                      {/if}
                    </div>
                  {/if}
                  {#if iepS1 && !iepExcl}
                    {#if iepS2}
                      <button class="iep-swap-btn" title="Swap slot 2 ? slot 3"
                        on:click={() => swapEnchantIndices(iepSlot, 1, 2)}><i class="fa fa-exchange" aria-hidden="true"></i></button>
                    {/if}
                    <div class="iep-slot">
                      <span class="iep-slot-num">3</span>
                      <EnchantSelect
                        value={iepS2}
                        options={iepOpts2}
                        on:change={e => setEnchantment(iepSlot, 2, e.detail)}
                      />
                      {#if iepS2}
                        <button class="iep-slot-clear" title="Clear slot 3"
                          on:click={() => setEnchantment(iepSlot, 2, '')}><i class="fa fa-times" aria-hidden="true"></i></button>
                      {/if}
                    </div>
                  {/if}
                </div>
                {#if iepExcl && iepS0}
                  <p class="iep-excl-note"><i class="fa fa-exclamation-triangle" aria-hidden="true"></i> Exclusive enchantment — only one slot available</p>
                {/if}
              </div>
            {/if}
          </div>
          
          <div class="right-column">
            <div class="wa-panel">
              <div class="wa-panel-header">
                <span class="wa-panel-title">Weapon Art</span>
              </div>
              <div class="wa-selected" class:wa-selected--invalid={!waAvailable}>
                  <div class="wa-selected-top">
                    <span class="wa-name">{_waDisplayName}</span>
                    {#if hasWACDR}
                      <Badge color="#34d399" size="sm">
                        <span class="wa-cd-old">{_waCooldown}s</span>
                        <span class="wa-cd-arrow"><i class="fa fa-arrow-right" aria-hidden="true"></i></span>
                        {Math.max(1, Math.floor(_waCooldown * cdr.waCDR))}s
                      </Badge>
                    {:else}
                      <Badge color="#34d399" size="sm">CD: {_waCooldown}s</Badge>
                    {/if}
                    {#if !waAvailable}
                      <Badge color="#f87171" size="sm"><i class="fa fa-exclamation-triangle" aria-hidden="true"></i> Req. not met</Badge>
                    {/if}
                  </div>
                </div>
                {#if availableWeaponArts.length > 1}
                    <div class="wa-available-list">
                      <span class="wa-avail-label">Available ({availableWeaponArts.length})</span>
                      <div class="wa-chips">
                        {#each availableWeaponArts as wa}
                          <button class="wa-chip" class:wa-chip--active={$build.selectedWeaponArt === wa.name}
                            on:click={() => build.update(s => ({ ...s, selectedWeaponArt: wa.name }))}>
                            {wa.name}
                          </button>
                        {/each}
                      </div>
                    </div>
                  {/if}
                </div>
                <div class="summary-stats">
                  <div class="ss-header">Stats</div>
                  {#if statRows.length === 0}
                    <p class="empty ss-empty">No stats yet.</p>
                  {:else}
                    <div class="ss-section">
                      {#each statRows as [k, v]}
                        <div class="ss-row">
                          <span class="ss-key">{formatLabel(k)}</span>
                          <RollValue value={formatStat(k, v)} classList="ss-val{v < 0 ? ' neg' : ''}" />
                        </div>
                      {/each}
                    </div>
                  {/if}
                </div> </div> </div> </div> {#if perkRows.length > 0}
        <div class="panel perks-panel">
          <div class="perks-tabs-header">
            <button class="perks-tab" class:perks-tab--active={activePerksTab === 'perks'}
              on:click={() => activePerksTab = 'perks'}>
              Perks &amp; Effects
              <span class="perk-count-badge">{perkRows.length}</span>
            </button>
            <button class="perks-collapse-btn" on:click={() => showPerksPanel = !showPerksPanel}>
              {showPerksPanel ? '▲' : '▼'}
            </button>
          </div>

          {#if showPerksPanel}
            {#if activePerksTab === 'perks'}
              <div class="perks-grid">
                {#each perkRows as [name, count]}
                  {@const perk = getPerk(name)}
                  <div class="perk-card">
                    <div class="perk-row">
                      <span class="perk-name">{name} <span class="perk-val">+{Math.round(count * 100) / 100}</span></span>
                    </div>
                    {#if perk?.description}
                      <p class="perk-desc">{formatPerkDescription(perk.description, count)}</p>
                    {/if}
                    {#if name === 'Emotional'}
                      <EmotionalTracker />
                    {/if}
                    {#if name === 'Propelling Fun'}
                      <PropellingFunTracker />
                    {/if}
                     {#if name === 'Perfection'}
                       <PerfectionTracker />
                     {/if}
                      {#if name === 'Cursed'}
                       <div class="corruption-widget">
                         <div class="corruption-head">
                           <div class="corruption-head-text">
                            <span class="corruption-title">Stored Corruption</span>
                            <span class="corruption-sub">Absorbed by destroying Binded Corruptions</span>
                          </div>
                          <div class="corruption-stepper">
                            <button
                               type="button"
                               class="corruption-step-btn"
                               on:click={() => adjustStoredCorruption(-1)}
                               aria-label="Decrease Stored Corruption"
                             ><i class="fa fa-minus" aria-hidden="true"></i></button>
                            <input
                               type="number"
                               min="0"
                               step="1"
                               class="corruption-input"
                               aria-label="Stored Corruption Amount"
                               bind:value={$build.storedCorruptionAmount}
                               on:change={clampStoredCorruption}
                            />
                            <button
                               type="button"
                               class="corruption-step-btn"
                               on:click={() => adjustStoredCorruption(1)}
                               aria-label="Increase Stored Corruption"
                            >+</button>
                          </div>
                         </div>
                         <div class="corruption-effects">
                           <span class="corruption-effect-chip corruption-effect-chip--dur" title="Debuff duration multiplier">
                             <span class="ce-label">Debuff Dur.</span>
                             <span class="ce-val">×{storedCorruptionDurationMult}</span>
                           </span>
                           <span class="corruption-effect-chip corruption-effect-chip--dmg" title="Increase to damage taken">
                             <span class="ce-label">Dmg Taken</span>
                             <span class="ce-val">+{storedCorruptionDmgTakenPct}%</span>
                           </span>
                         </div>
                        </div>
                      {/if}
                  </div>
                {/each}
              </div>
              <div class="boosts-layout">

              </div>
            {/if}
          {/if}
        </div>
      {/if}
      <BuffList />

      {#if isDraconic}
        <div class="panel draconic-panel">
          <div class="draconic-panel-header">
            <span class="draconic-panel-title">
              Draconic Rune
              {#if dracoColor && isDragonBlooded}
                <Badge color={dracoColor.color} size="sm">
                  {dracoColor.label} · {dracoColor.stat.charAt(0).toUpperCase() + dracoColor.stat.slice(1)} Type
                </Badge>
              {/if}

              {#if !selectedDraconicAbility}
                <span class="draco-select-hint">Pick your Rune Infusion ability below</span>
              {/if}
            </span>
          </div>
          <div class="draconic-abilities">

             <button type="button" class="draconic-ability-card draconic-ability-card--selectable"
              class:draconic-ability-card--selected={$build.draconicRuneInfusion === 'claw'}
              class:draconic-ability-card--unselected={$build.draconicRuneInfusion && $build.draconicRuneInfusion !== 'claw'}
              on:click={() => selectDraconicAbility('claw')}>
              <div class="dab-header">
                <span class="dab-name">Dragon Claw</span>
                {#if $build.draconicRuneInfusion === 'claw'}<Badge variant="draco" size="xs"><i class="fa fa-check"></i> Selected</Badge>{/if}
                <div class="dab-cds">
                  {#if draconicClawBubbleHasCDR}
                    <span class="dab-cd-old">{draconicBaseCDs.claw}s</span>
                    <span class="dab-cd-arrow"><i class="fa fa-arrow-right" aria-hidden="true"></i></span>
                    <span class="dab-cd">{draconicClawFinalCD}s</span>
                  {:else}
                    <span class="dab-cd">CD: {draconicBaseCDs.claw}s</span>
                  {/if}
                </div>
              </div>
              <div class="dab-stats">
                <div class="dab-stat-row">
                  <span class="dab-stat-k">Damage</span>
                  <span class="dab-stat-v dab-stat-v--dmg">{linearDmg(DRAGON_CLAW_BASE_DAMAGE, DRAGON_CLAW_DAMAGE_PER_STACK, draconicPerkAmt)}</span>
                </div>
                <DraconicAbilityStats
                  {dracoColor}
                  poiseDmg={60}
                  healHoly={linearHeal(DRAGON_CLAW_HOLY_HEAL_BASE, DRAGON_CLAW_HOLY_HEAL_PER_STACK, draconicPerkAmt)}
                  healWater={linearHeal(DRAGON_CLAW_WATER_HEAL_BASE, DRAGON_CLAW_WATER_HEAL_PER_STACK, draconicPerkAmt)}
                  showHoly={isDragonBlooded && $build.draconicColor === 'holy'}
                  showWater={isDragonBlooded && $build.draconicColor === 'water'}
                />
                <div class="dab-notes">Guardbreaks</div>
              </div>
              </button>

            <button type="button" class="draconic-ability-card draconic-ability-card--infusion draconic-ability-card--selectable"
              class:draconic-ability-card--selected={$build.draconicRuneInfusion === 'infusion'}
              class:draconic-ability-card--unselected={$build.draconicRuneInfusion && $build.draconicRuneInfusion !== 'infusion'}
              on:click={() => selectDraconicAbility('infusion')}>
              <div class="dab-header">
                <span class="dab-name">Dragon Infusion</span>
                {#if $build.draconicRuneInfusion === 'infusion'}<Badge variant="draco" size="xs"><i class="fa fa-check"></i> Selected</Badge>{/if}
                <div class="dab-cds">
                  {#if draconicHasCDR}
                    <span class="dab-cd-old">{draconicBaseCDs.infusion}s</span>
                    <span class="dab-cd-arrow"><i class="fa fa-arrow-right" aria-hidden="true"></i></span>
                    <span class="dab-cd">{draconicFinalCDs.infusion}s</span>
                  {:else}
                    <span class="dab-cd">CD: {draconicBaseCDs.infusion}s</span>
                  {/if}
                  <span class="dab-duration">20s duration</span>
                </div>
              </div>
              <div class="dab-stats">
                <div class="dab-stat-row">
                  <span class="dab-stat-k">Dmg Type</span>
                  <span class="dab-stat-v" style={dracoColor ? `color:${dracoColor.color}` : ''}>
                    +{dragonInfusionPreviewPotency} {dracoColor ? dracoColor.stat : 'physical'}
                  </span>
                </div>

                {#if draconicColorEffectRows.length > 0}
                  <div class="dab-stat-row" style="padding:2px 6px;opacity:.45;font-size:.6rem;">
                    <span style="text-transform:uppercase;letter-spacing:.12em;color:var(--ink-muted)">
                      {dracoColor?.label ?? ''} bonus
                    </span>
                  </div>
                  {#each draconicColorEffectRows as row}
                    <div class="dab-stat-row">
                      <span class="dab-stat-k">{row.k}</span>
                      <span class="dab-stat-v" style={dracoColor ? `color:${dracoColor.color}` : ''}>{row.v}</span>
                    </div>
                  {/each}
                {/if}
              </div>
              <div class="dab-notes">Does not apply to attacks without proc coefficient</div>
            </button>

            <button type="button" class="draconic-ability-card draconic-ability-card--selectable"
              class:draconic-ability-card--selected={$build.draconicRuneInfusion === 'bubble'}
              class:draconic-ability-card--unselected={$build.draconicRuneInfusion && $build.draconicRuneInfusion !== 'bubble'}
              on:click={() => selectDraconicAbility('bubble')}>
              <div class="dab-header">
                <span class="dab-name">Dragon Bubble</span>
                {#if $build.draconicRuneInfusion === 'bubble'}<Badge variant="draco" size="xs"><i class="fa fa-check"></i> Selected</Badge>{/if}
                <div class="dab-cds">
                  {#if draconicClawBubbleHasCDR}
                    <span class="dab-cd-old">{draconicBaseCDs.bubble}s</span>
                    <span class="dab-cd-arrow"><i class="fa fa-arrow-right" aria-hidden="true"></i></span>
                    <span class="dab-cd">{draconicBubbleFinalCD}s</span>
                  {:else}
                    <span class="dab-cd">CD: {draconicBaseCDs.bubble}s</span>
                  {/if}
                </div>
              </div>
              <div class="dab-stats">
                <div class="dab-stat-row">
                  <span class="dab-stat-k">Damage</span>
                  <span class="dab-stat-v dab-stat-v--dmg">{linearDmg(DRAGON_BUBBLE_BASE_DAMAGE, DRAGON_BUBBLE_DAMAGE_PER_STACK, draconicPerkAmt)}</span>
                </div>
                <DraconicAbilityStats
                  {dracoColor}
                  poiseDmg={45}
                  healHoly={linearHeal(DRAGON_BUBBLE_HOLY_HEAL_BASE, DRAGON_BUBBLE_HOLY_HEAL_PER_STACK, draconicPerkAmt)}
                  healWater={linearHeal(DRAGON_BUBBLE_WATER_HEAL_BASE, DRAGON_BUBBLE_WATER_HEAL_PER_STACK, draconicPerkAmt)}
                  showHoly={isDragonBlooded && $build.draconicColor === 'holy'}
                  showWater={isDragonBlooded && $build.draconicColor === 'water'}
                />
              </div>
              <div class="dab-notes">Goes through walls · Detonates on contact</div>
            </button>
          </div>
        </div>
      {/if}

      <div class="panel details-panel">
        <div class="details-tabs-header">
          <button class="details-tab" class:details-tab--active={activeDetailsTab === 'selection'}
            on:click={() => activeDetailsTab = 'selection'}>
            Selection Details
          </button>
          {#if weaponResult}
            <button class="details-tab" class:details-tab--active={activeDetailsTab === 'weapon'}
              on:click={() => activeDetailsTab = 'weapon'}>
              {isMonk ? 'Monk Weapon' : 'Weapon'}
              {#if weaponResult.finalWeaponType}
                <Badge color={isMonk ? '#e879f9' : '#fb923c'} size="sm">{weaponResult.finalWeaponType}</Badge>
              {/if}
            </button>
          {/if}
          <button class="details-collapse-btn" aria-label={showDetailsPanel ? 'Collapse details' : 'Expand details'} on:click={() => showDetailsPanel = !showDetailsPanel}>
            <i class="fa" class:fa-chevron-up={showDetailsPanel} class:fa-chevron-down={!showDetailsPanel} aria-hidden="true"></i>
          </button>
        </div>

        {#if showDetailsPanel}
          {#if activeDetailsTab === 'selection'}
            {#if !hasDetails}
              <p class="empty" style="padding:12px 0">Click cells above to select items and see details.</p>
            {:else}
              <div class="detail-layout">
                {#if identityCards.length > 0}
                  <div class="identity-col">
                    {#each identityCards as card}
                      <div class="detail-card">
                        <div class="detail-head">
                          <span class="detail-type">{card.title}</span>
                          <span class="detail-name">{card.label}</span>
                        </div>
                        {#if card.description}<p class="detail-desc">{card.description}</p>{/if}
                        {#if Object.keys(card.stats).length}
                          <div class="stat-list">
                            {#each Object.entries(card.stats).filter(([,v]) => v !== 0) as [k,v]}
                              <div class="stat-row"><span>{formatLabel(k)}</span><span class="stat-val" class:neg={v < 0}>{formatStat(k, v as number)}</span></div>
                            {/each}
                          </div>
                        {/if}
                        {#if card.perks.length}
                          <div class="perk-list">
                            {#each card.perks as p}
                              <div class="perk-row"><span>{p.name} <span class="perk-val">+{p.amount}</span></span></div>
                            {/each}
                          </div>
                        {/if}
                      </div>
                    {/each}
                  </div>
                {/if}

                {#if slotGroups.length > 0}
                  <div class="gear-grid">
                    {#each slotGroups as group}
                      <div class="slot-col">
                        {#if group.main}
                          <div class="detail-card">
                            <div class="detail-head">
                              <span class="detail-type">{group.main.title}</span>
                              <span class="detail-name">{group.main.label}</span>
                              {#if group.main.enchants && group.main.enchants.length > 0}
                                <div class="detail-enchant-tags">
                                  {#each group.main.enchants as enc}
                                    <span class="enchant-tag">{enc.name}</span>
                                  {/each}
                                </div>
                              {/if}
                            </div>
                            {#if group.main.description}<p class="detail-desc">{group.main.description}</p>{/if}
                            {#if group.main.extras?.length}{#each group.main.extras as ex}<p class="detail-extra">{ex}</p>{/each}{/if}
                            {#if group.main.title === 'Rune' && hasRuneCDR}
                              <div class="cdr-block">
                                <div class="cdr-block-header"><span class="cdr-icon"><i class="fa fa-clock-o" aria-hidden="true"></i></span><span class="cdr-title">Rune CDR Breakdown</span></div>
                                {#if cdr.runeSetCD != null}<div class="cdr-step"><span class="cdr-source">Gladiatorial Rage</span><span class="cdr-mult">Sets CD = {cdr.runeSetCD}s</span></div>{/if}
                                {#each cdr.runeBreakdown as step}
                                  <div class="cdr-step">
                                    <span class="cdr-source">{step.source}</span>
                                    <span class="cdr-mult" class:cdr-mult--increase={step.multiplier > 1}>
                                      {step.multiplier > 1 ? '+' : '-'}{Math.abs(step.pct)}%
                                    </span>
                                  </div>
                                {/each}
                                {#each runes.filter(r => r.name === $build.rune).slice(0,1) as rune}
                                  {#if rune.name === 'Foot Dive Rune'}
                                    <div class="cdr-dual-label">{$build.footDiveHit ? 'Hit' : 'Miss'}</div>
                                    <CdrStepsCalc
                                      breakdown={cdr.runeBreakdown}
                                      baseCd={effRuneCd}
                                      setCD={cdr.runeSetCD ?? null}
                                    />
                                  {:else}
                                    <CdrStepsCalc
                                      breakdown={cdr.runeBreakdown}
                                      baseCd={effRuneCd}
                                      setCD={cdr.runeSetCD ?? null}
                                    />
                                  {/if}
                                {/each}
                              </div>
                            {/if}
                            {#if Object.keys(group.main.stats).length}
                              <div class="stat-list">
                                {#each Object.entries(group.main.stats).filter(([,v]) => v !== 0) as [k,v]}
{@render statRow(k, v as number)}
                                {/each}
                              </div>
                            {/if}
                            {#if group.main.perks.length}
                              <div class="perk-list">
                                {#each group.main.perks as p}
                                  <div class="perk-row" class:perk-row--enchant={p.fromEnchant}>
                                    <span>{p.name} <span class="perk-val" class:perk-val--enchant={p.fromEnchant}>+{p.amount}</span></span>
                                  </div>
                                {/each}
                              </div>
                            {/if}
                          </div>
                        {/if}

                        {#if group.infusion}
                          <div class="inf-bridge">
                            <span class="inf-bridge-line"></span>
                            <span class="inf-bridge-icon">inf</span>
                            <span class="inf-bridge-line"></span>
                          </div>
                          <div class="detail-card detail-card--infusion">
                            <div class="detail-head">
                              <span class="detail-type detail-type--infusion">{group.infusion.title}</span>
                              <span class="detail-name">{group.infusion.label}</span>
                            </div>
                            {#if Object.keys(group.infusion.stats).length}
                              <div class="stat-list">
                                {#each Object.entries(group.infusion.stats).filter(([,v]) => v !== 0) as [k,v]}
                                  <div class="stat-row stat-row--infusion"><span>{formatLabel(k)}</span><span class="stat-val stat-val--infusion" class:neg={v < 0}>{formatStat(k, v as number)}</span></div>
                                {/each}
                              </div>
                            {/if}
                            {#if group.infusion.perks.length}
                              <div class="perk-list">
                                {#each group.infusion.perks as p}
                                  <div class="perk-row"><span>{p.name} <span class="perk-val">+{p.amount}</span></span></div>
                                {/each}
                              </div>
                            {/if}
                            <div class="infusion-note">Stats x0.5 · Perks full</div>
                          </div>
                        {/if}
                      </div>
                    {/each}
                  </div>
                {/if}
              </div>
            {/if}

          {:else if activeDetailsTab === 'weapon' && weaponResult}
  <div class="detail-card wa-detail-card" class:wa-selected--invalid={!waAvailable} style="margin-bottom:10px;">
    <div class="detail-head">
      <span class="detail-type" style="color:var(--accent3)">Weapon Art</span>
      <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
        <span class="detail-name">{_waDisplayName}</span>
        {#if hasWACDR}
          <Badge color="#34d399" size="sm">
            <span class="wa-cd-old">{_waCooldown}s</span>
            <span class="wa-cd-arrow"><i class="fa fa-arrow-right" aria-hidden="true"></i></span>
            {Math.max(1, Math.floor(_waCooldown * cdr.waCDR))}s
          </Badge>
        {:else}
          <Badge color="#34d399" size="sm">CD: {_waCooldown}s</Badge>
        {/if}
        {#if !waAvailable}<Badge color="#f87171" size="sm"><i class="fa fa-exclamation-triangle" aria-hidden="true"></i> Req. not met</Badge>{/if}
      </div>
    </div>
    <p class="wa-desc">{selectedWA.description}</p>
    {#if selectedWA.damageType}
      <div class="wa-stat-row" style="align-items: flex-start;">
        <span class="wa-stat-key" style="margin-top: 4px;">Damage & Type</span>
        
        <div style="flex: 1; display: flex; flex-direction: column; gap: 6px;">
          
          {#if selectedWA.hitDamageTypes && selectedWA.hitDamageTypes.length > 0 && selectedWA.baseDamage}
            {@const dmgParts = selectedWA.baseDamage.split('+')}
            {#each selectedWA.hitDamageTypes as dtStr, i}
              {@const currentDmg = (dmgParts[i] || '').trim()}
              {@const hitSc = selectedWA.hitScalings?.[i]} 
              <div style="display: flex; align-items: center; gap: 10px; padding: 4px 8px; border-radius: 4px; border: 1px solid rgba(255,255,255,0.04); background: rgba(255,255,255,0.02); ">
                <span class="wa-stat-val" style="font-family: monospace; font-size: 0.8rem; font-weight: 600; min-width: 100px; flex-shrink:0;">
                  {currentDmg}
                </span>
                <div class="damage-type-grid">
                  {#if dtStr === 'Same as weapon'}
                    {#each Object.entries(weaponDamageTypesWithBonus) as [k, v]}
                      <div class="damage-type-pill">
                        <span class="dt-name">{k.charAt(0).toUpperCase() + k.slice(1)}</span>
                        <span class="dt-val">{v}x</span>
                      </div>
                    {/each}
                  {:else}
                    {#each dtStr.split('+') as part}
                      {@const pts = part.trim().split(' ')}
                      <div class="damage-type-pill">
                        <span class="dt-name">{pts[1]}</span>
                        <span class="dt-val">{pts[0]}x</span>
                      </div>
                    {/each}
                  {/if}
                </div>
                {#if hitSc === 'Same as weapon' && weaponResult}
                  <div class="scaling-grid">
                    {#each Object.entries(weaponResult.scalings) as [k, v]}
                      <div class="scaling-pill"><span class="sc-name">{formatScalingLabel(k)}</span><span class="sc-val">{fmtScaling(v)}</span></div>
                    {/each}
                  </div>
                {:else if hitSc}
                  <div class="scaling-grid">
                    {#each (() => {
                      const pills = []
                      const re = /([\d.]+)\s*(Physical|Magic|Fire|Water|Earth|Air|Hex|Holy|Dex(?:terity)?|Summon)/gi
                      let m
                      while ((m = re.exec(hitSc)) !== null)
                        pills.push({ label: (/dex/i.test(m[2]) ? 'Dexterity' : m[2]) + ' Scaling', val: m[1] })
                      return pills
                    })() as pill}
                      <div class="scaling-pill"><span class="sc-name">{pill.label}</span><span class="sc-val">{pill.val}</span></div>
                    {/each}
                  </div>
                {/if}
              </div>
            {/each}

          {:else if _bomberChargeAmt > 0 && selectedWA.name === 'Retaliate'}
            <div style="display: flex; align-items: center; gap: 10px; padding: 4px 8px; border-radius: 4px; border: 1px solid rgba(255,255,255,0.04); background: rgba(255,255,255,0.02);">
              <span class="wa-stat-val" style="flex-shrink:0;">{BOMBER_CHARGE_BASE} × (1 + {BOMBER_CHARGE_PCT_PER_STACK}×{_bomberChargeAmt}) × (1 + {BOMBER_CHARGE_MISSING_HP_MULT}×missingHP%)</span>
              <div class="damage-type-grid">
                <div class="damage-type-pill"><span class="dt-name">Holy</span><span class="dt-val">0.5x</span></div>
                <div class="damage-type-pill"><span class="dt-name">True</span><span class="dt-val">0.5x</span></div>
              </div>
            </div>
          {:else}
            {@const dmgOnly = selectedWA.baseDamage ?.replace(/\+?\s*[\d.×x\s]+healing/gi,'').trim()}
            <div style="display: flex; align-items: center; gap: 10px; padding: 4px 8px; border-radius: 4px;  border: 1px solid rgba(255,255,255,0.04); background: rgba(255,255,255,0.02);">
              {#if dmgOnly}
                <span class="wa-stat-val" style="flex-shrink:0;">{dmgOnly}</span>
              {/if}
              {#if selectedWA.damageType}
                <div class="damage-type-grid">
                  {#if selectedWA.damageType === 'Same as weapon' && weaponResult}
                    {#if _weightySlamAmt > 0 && selectedWA.name === 'Slam'}
                      <div class="damage-type-pill">
                        <span class="dt-name">Physical</span>
                        <span class="dt-val">1x</span>
                      </div>
                    {:else}
                      {#each Object.entries(weaponDamageTypesWithBonus) as [k, v]}
                        <div class="damage-type-pill">
                          <span class="dt-name">{k.charAt(0).toUpperCase() + k.slice(1)}</span>
                          <span class="dt-val">{v}x</span>
                        </div>
                      {/each}
                    {/if}
                  {:else if selectedWA.damageType.includes('Highest damage type') && highestDamageType && weaponResult}
                    <div style="display:flex;flex-direction:column;gap:3px;">
                      <div class="damage-type-grid">
                        <div class="damage-type-pill damage-type-pill--highest">
                          <span class="dt-name">{highestDamageType.charAt(0).toUpperCase() + highestDamageType.slice(1)}</span>
                          <span class="dt-val">1.0x</span>
                        </div>
                      </div>
                      <span class="wa-highest-hint">(highest of: {Object.entries(weaponDamageTypesWithBonus).map(([k,v]) => `${k} ${v}x`).join(', ')})</span>
                    </div>
                  {:else}
                    {#each selectedWA.damageType.split('+') as type}
                      {@const pts = type.trim().split(' ')}
                      <div class="damage-type-pill">
                        <span class="dt-name">{pts[1] ?? type.trim()}</span>
                        <span class="dt-val">{pts[0] ? pts[0] + 'x' : ''}</span>
                      </div>
                    {/each}
                  {/if}
                </div>
              {/if}
            </div>
          {/if}
        </div>
      </div>
    {/if}
    {#if selectedWA.baseHealing != null}
      {@const charge = selectedWA.charge}
      <div class="wa-stat-row">
        <span class="wa-stat-key">Healing</span>
        <div style="display:flex;flex-wrap:wrap;gap:8px;flex:1;">
          <span class="wa-stat-val heal-val">
            {charge
              ? `${selectedWA.baseHealing} – ${Math.round(selectedWA.baseHealing * (1 + charge.pctPerSecond * charge.maxSeconds) * 100) / 100}`
              : selectedWA.baseHealing}
            <span class="heal-label">{charge ? 'heal (up to full charge)' : 'heal'}</span>
          </span>
        </div>
      </div>
    {:else if selectedWA.baseDamage && /healing/i.test(selectedWA.baseDamage)}
      {@const healMatches =selectedWA.baseDamage.match(/[\d.×x\s]+healing/gi)}
      {#if healMatches?.length}
        <div class="wa-stat-row">
          <span class="wa-stat-key">Healing</span>
          <div style="display:flex;flex-wrap:wrap;gap:8px;flex:1;">
            {#each healMatches as heal}
              {@const formattedHeal =heal.replace(/healing/gi,'').replace(/×/g,'x').trim()}
        {@const isMultiHeal =formattedHeal.includes('x')}
        <span class="wa-stat-val heal-val">
          {formattedHeal}
          <span class="heal-label">{isMultiHeal ? 'ticks' : 'heal'}</span>
        </span>
            {/each}
          </div>
        </div>
      {/if}
    {/if}
    {#if selectedWA.scaling}
      <div class="wa-stat-row">
        <span class="wa-stat-key">Scaling</span>
        {#if _bomberChargeAmt > 0 && selectedWA.name === 'Retaliate'}
          <div class="scaling-grid" style="flex:1">
            <div class="scaling-pill"><span class="sc-name">Holy Scaling</span><span class="sc-val">0.4</span></div>
            <div class="scaling-pill"><span class="sc-name">Magic Scaling</span><span class="sc-val">0.4</span></div>
          </div>
        {:else if selectedWA.scaling === 'Same as weapon' && weaponResult}
          <div class="scaling-grid" style="flex:1">
            {#each Object.entries(weaponResult.scalings) as [k, v]}
              <div class="scaling-pill"><span class="sc-name">{formatScalingLabel(k)}</span><span class="sc-val">{fmtScaling(v)}</span></div>
            {/each}
          </div>
        {:else if selectedWA.hitScalings && selectedWA.hitScalings.length > 0}
      <span class="wa-stat-val" style="font-size:.74rem;color:var(--ink-muted);font-style:italic;">Per-hit (see above)</span>
        {:else if waScalingParsed}
          <div class="scaling-grid" style="flex:1">
            {#each waScalingParsed as pill}
              <div class="scaling-pill"><span class="sc-name">{pill.label}</span><span class="sc-val">{pill.val}</span></div>
            {/each}
          </div>
        {:else}
          <span class="wa-stat-val">{selectedWA.scaling}</span>
        {/if}
      </div>
    {/if}
    {#if selectedWA.extras?.length}
      {#each selectedWA.extras as ex}
        <div class="wa-stat-row wa-stat-row--extra"><span class="wa-stat-val wa-stat-val--extra">{ex}</span></div>
      {/each}
    {/if}
    {#if !waAvailable && waUnmetReqs.length > 0}
      <div class="wa-req-block">
        <span class="wa-req-title">Requirements not met:</span>
        {#each waUnmetReqs as item}<div class="wa-req-item">{item}</div>{/each}
      </div>
    {/if}

    {#if toggleableCdrPerks.length > 0}
      <div class="cdr-toggle-row">
        {#each toggleableCdrPerks as perkName}
          {@const isOn = $build.cdrToggles?.[perkName] !== false}
          <button class="cdr-toggle-chip" class:cdr-toggle-chip--off={!isOn}
            on:click={() => toggleCdrPerk(perkName)}>
            {isOn ? '✓' : '✕'} {perkName}
          </button>
        {/each}
      </div>
    {/if}
    {#if hasWACDR}
      <div class="cdr-block" style="margin-top:6px;">
        <div class="cdr-block-header"><span class="cdr-icon"><i class="fa fa-clock-o" aria-hidden="true"></i></span><span class="cdr-title">Weapon Art CDR</span></div>
        {#each cdr.waBreakdown as step}
          <div class="cdr-step">
            <span class="cdr-source">{step.source}</span>
            <span class="cdr-mult" class:cdr-mult--increase={step.multiplier > 1}>
              {step.multiplier > 1 ? '+' : '-'}{Math.abs(step.pct)}%
            </span>
          </div>
        {/each}
        <CdrStepsCalc breakdown={cdr.waBreakdown} baseCd={_waCooldown} />
      </div>
    {/if}
    {#if _appWaAvgTotal}
      <div class="wa-avg-total-box">
        <div class="wa-atb-left">
          <span class="wa-atb-label">Avg Total</span>
          <span class="wa-atb-hint">~{_appWaAvgTotal.total} stars · {_appWaAvgTotal.starsPerType}/type · base only</span>
        </div>
        <span class="wa-atb-base">{_appWaAvgTotal.rawTotal}</span>
      </div>
    {/if}
      </div>
            <div class="weapon-result-layout">
              {#if weaponResult.part1Name}
                {@const part1Data = isMonk ? getGlove(weaponResult.part1Name) : getBlade(weaponResult.part1Name)}
                <div class="detail-card weapon-card" class:weapon-card--blade={!isMonk} class:weapon-card--glove={isMonk}>
                  <div class="detail-head">
                    <span class="detail-type" class:weapon-type-label={!isMonk} class:monk-type-label={isMonk}>
                      {weaponResult.part1TypeLabel} · {weaponResult.part1Type}
                    </span>
                    <span class="detail-name">{weaponResult.part1Name}</span>
                    <Badge color={isMonk ? '#e879f9' : '#fb923c'} size="xs" square>T{part1Data?.tier}</Badge>
                  </div>
                  {#if part1Data?.attackSpeed != null}
                    <div class="weapon-meta-row"><span class="weapon-meta-label">Attack Speed</span><span class="weapon-meta-val">{part1Data.attackSpeed}x</span></div>
                  {/if}
                  {#if Object.keys(part1DamageTypes).length}
                    <div class="weapon-section-label">Damage Types</div>
                    <div class="damage-type-grid">
                      {#each Object.entries(part1DamageTypes) as [k, v]}
                        <div class="damage-type-pill"><span class="dt-name">{formatDmgTypeLabel(k)}</span><span class="dt-val">{v}x</span></div>
                      {/each}
                    </div>
                  {/if}
                  {#if Object.keys(weaponResult.part1RawScalings).length}
                    <div class="weapon-section-label">Scalings</div>
                    <div class="scaling-grid">
                      {#each Object.entries(weaponResult.part1RawScalings) as [k, rawVal]}
                        {@const finalVal = weaponResult.part1FinalScalings[k] ?? rawVal}
                        {@const boosted = weaponResult.shrineActive && finalVal !== rawVal}
                        <div class="scaling-pill" class:scaling-pill--boosted={boosted}>
                          <span class="sc-name">{formatScalingLabel(k)}</span>
                          {#if boosted}<span class="sc-val-old">{fmtScaling(rawVal)}</span><span class="sc-val sc-val--new">{fmtScaling(finalVal)}</span>
                          {:else}<span class="sc-val">{fmtScaling(rawVal)}</span>{/if}
                        </div>
                      {/each}
                    </div>
                  {/if}
                  {#if part1Data && Object.keys(part1Data.stats).length}
    <div class="stat-list">
    {#each Object.entries(part1Data.stats).filter(([k,v]) => v !== 0 && !k.endsWith('Type') && !k.endsWith('Scaling')) as [k, rawVal]}
      {@const shrineFinal = (weaponResult.part1FinalStats as Record<string,number>)[k] ?? rawVal}
      {@const shrineRaw = (weaponResult.part1RawStats as Record<string,number>)[k] ?? rawVal}
      {@const boosted = shrineFinal !== (rawVal as number)}
    <div class="stat-row" class:stat-row--boosted={boosted}>
      <span>{formatLabel(k)}</span>
      <div class="stat-val-group">
        {#if boosted}
          <span class="stat-val stat-val-ghost" class:neg={(rawVal as number) < 0}>{formatStat(k, shrineRaw as number)}</span>
          <span class="stat-val stat-val--new" class:neg={shrineFinal < 0}>{formatStat(k, shrineFinal as number)}</span>
        {:else}
          <span class="stat-val" class:neg={shrineFinal < 0}>{formatStat(k, shrineFinal as number)}</span>
        {/if}
      </div>
    </div>
  {/each}
    </div>
  {/if}
                  {#if (part1Data as any)?.perks?.length}
                  <div class="perk-list">
                    {#each ((part1Data as any)?.perks ?? []) as p, pi}
                      {@const bonusAmt = (isMonk && pi === 0) ? p.amount + monkGlovePerkBonus : p.amount}
                      <div class="perk-row">
                        <span>{p.name} <span class="perk-val">+{bonusAmt}</span></span>
                        {#if isMonk && pi === 0 && monkGlovePerkBonus > 0}
                          <span class="monk-perk-bonus">(+{monkGlovePerkBonus} Monk)</span>
                        {/if}
                      </div>
                    {/each}
                  </div>
                {/if}
                </div>
              {:else}
                <div class="detail-card weapon-card weapon-card--empty"><p class="empty">No {part1Label.toLowerCase()} selected.</p></div>
              {/if}

              <div class="weapon-combine">
                <div class="weapon-combine-line"></div>
                <div class="weapon-combine-icon" class:monk-combine-icon={isMonk}>+</div>
                <div class="weapon-combine-line"></div>
              </div>

              {#if weaponResult.part2Name}
                {@const part2Data = isMonk ? getEssence(weaponResult.part2Name) : getHandle(weaponResult.part2Name)}
                <div class="detail-card weapon-card" class:weapon-card--handle={!isMonk} class:weapon-card--essence={isMonk}>
                  <div class="detail-head">
                    <span class="detail-type" class:weapon-type-label--handle={!isMonk} class:monk-type-label--essence={isMonk}>
                      {weaponResult.part2TypeLabel} · {weaponResult.part2Type}
                    </span>
                    <span class="detail-name">{weaponResult.part2Name}</span>
                    <Badge color={isMonk ? '#e879f9' : '#34d399'} size="xs" square>T{part2Data?.tier}</Badge>
                  </div>
                  {#if part2Data?.attackSpeed != null}
                    <div class="weapon-meta-row"><span class="weapon-meta-label">Attack Speed</span><span class="weapon-meta-val">{part2Data.attackSpeed}x</span></div>
                  {/if}
                  {#if Object.keys(part2DamageTypes).length}
                    <div class="weapon-section-label">Damage Types</div>
                    <div class="damage-type-grid">
                      {#each Object.entries(part2DamageTypes) as [k, v]}
                        <div class="damage-type-pill"><span class="dt-name">{formatDmgTypeLabel(k)}</span><span class="dt-val">{v}x</span></div>
                      {/each}
                    </div>
                  {/if}
                  {#if Object.keys(weaponResult.part2RawScalings).length}
                    <div class="weapon-section-label">Scalings</div>
                    <div class="scaling-grid">
                      {#each Object.entries(weaponResult.part2RawScalings) as [k, rawVal]}
                        {@const finalVal = weaponResult.part2FinalScalings[k] ?? rawVal}
                        {@const boosted = weaponResult.shrineActive && finalVal !== rawVal}
                        <div class="scaling-pill" class:scaling-pill--boosted={boosted}>
                          <span class="sc-name">{formatScalingLabel(k)}</span>
                          {#if boosted}<span class="sc-val-old">{fmtScaling(rawVal)}</span><span class="sc-val sc-val--new">{fmtScaling(finalVal)}</span>
                          {:else}<span class="sc-val">{fmtScaling(rawVal)}</span>{/if}
                        </div>
                      {/each}
                    </div>
                  {/if}
                  {#if part2Data && Object.keys(part2Data.stats).length}
                    <div class="stat-list">
                      {#each Object.entries(part2Data.stats).filter(([k,v]) => v !== 0 && !k.endsWith('Type') && !k.endsWith('Scaling')) as [k, rawVal]}
                        {@const finalVal = (weaponResult.part2FinalStats as Record<string,number>)[k] ?? rawVal}
                        {@const boosted = weaponResult.shrineActive && finalVal !== rawVal}
                        <div class="stat-row" class:stat-row--boosted={boosted}>
                          <span>{formatLabel(k)}</span>
                          <div class="stat-val-group">
                            {#if boosted}
                              <span class="stat-val stat-val-ghost" class:neg={rawVal < 0}>{formatStat(k, rawVal as number)}</span>
                              <span class="stat-val stat-val--new" class:neg={finalVal < 0}>{formatStat(k, finalVal as number)}</span>
                            {:else}
                              <span class="stat-val" class:neg={rawVal < 0}>{formatStat(k, rawVal as number)}</span>
                            {/if}
                          </div>
                        </div>
                      {/each}
                    </div>
                  {/if}
                  {#if (part2Data as any)?.perks?.length}
                    <div class="perk-list">
                      {#each ((part2Data as any)?.perks ?? []) as p}
                        <div class="perk-row"><span>{p.name} <span class="perk-val">+{p.amount}</span></span></div>
                      {/each}
                    </div>
                  {/if}
                </div>
              {:else}
                <div class="detail-card weapon-card weapon-card--empty"><p class="empty">No {part2Label.toLowerCase()} selected.</p></div>
              {/if}

              {#if weaponResult.part1Name && weaponResult.part2Name}
                <div class="weapon-combine weapon-combine--arrow">
                  <div class="weapon-combine-line"></div>
                  <div class="weapon-combine-icon"><i class="fa fa-arrow-right" aria-hidden="true"></i></div>
                  <div class="weapon-combine-line"></div>
                </div>
                <div class="weapon-combined-card" class:weapon-combined-card--monk={isMonk}>
                  <div class="weapon-combined-header">
                    <div class="weapon-combined-left">
                      <span class="weapon-combined-title" class:monk-combined-title={isMonk}>{isMonk ? 'Combined Fists' : 'Combined Weapon'}</span>
                      {#if weaponResult.finalWeaponType}
                        <Badge color={isMonk ? '#e879f9' : '#fb923c'} size="sm">{weaponResult.finalWeaponType}</Badge>
                      {:else}
                        <Badge variant="muted" size="sm">None</Badge>
                      {/if}
                      {#if weaponResult.weaponModifier}<Badge variant="purple" size="sm">{isMonk ? '' : 'via '}{weaponResult.weaponModifier}</Badge>{/if}
                      {#if weaponResult.hybridActive}<Badge color="#10b981" size="sm">Hybrid</Badge>{/if}
                    </div>
                    <div style="display:flex;align-items:center;gap:6px;flex-wrap:wrap;">
                      <span class="weapon-combined-speed">{weaponResult.attackSpeed}x Attack Speed</span>
                      {#if $build.race === 'KITSUNE'}
                        <span class="weapon-speed-race-bonus">+0.1 from Kitsune</span>
                      {/if}
                    </div>
                  </div>
                  {#if Object.keys(weaponDamageTypesWithBonus).length}
                    <div class="weapon-section-label">Damage Types</div>
                    <div class="damage-type-grid">
                      {#each Object.entries(weaponDamageTypesWithBonus) as [k, v]}
                        {@const base = weaponResult.damageTypes[k] ?? 0}
                        {@const bonus = weaponEnchantDmgBonus[k] ?? 0}
                        <div class="damage-type-pill" class:damage-type-pill--boosted={bonus > 0}>
                          <span class="dt-name">{formatDmgTypeLabel(k)}</span>
                          {#if bonus > 0}
                            <span class="dt-val-old">{base}x</span>
                            <span class="dt-val dt-val--boosted">{v}x</span>
                          {:else}
                            <span class="dt-val">{v}x</span>
                          {/if}
                        </div>
                      {/each}
                    </div>
                  {/if}
                                  {#if Object.keys(weaponResult.scalings).length}
                    <div class="weapon-section-label">Scalings</div>
                    <div class="scaling-grid">
                      {#each Object.entries(weaponResult.scalings) as [k, v]}
                        <div class="scaling-pill"><span class="sc-name">{formatScalingLabel(k)}</span><span class="sc-val">{fmtScaling(v)}</span></div>
                      {/each}
                    </div>
                  {/if}
                  {#if Object.keys(weaponResult.stats).length}
                    <div class="weapon-section-label">Stats</div>
                    <div class="stat-list">
                      {#each Object.entries(weaponResult.stats).filter(([k,v]) => v !== 0 && !k.endsWith('Type') && !k.endsWith('Scaling')) as [k,v]}
                        <div class="stat-row"><span>{formatLabel(k)}</span><span class="stat-val" class:neg={v < 0}>{formatStat(k, v as number)}</span></div>
                      {/each}
                    </div>
                  {/if}
                  {#if Object.keys(weaponResult.perks).length}
                    <div class="weapon-section-label">Perks</div>
                    <div class="perk-list">
                      {#each Object.entries(weaponResult.perks) as [name, amount]}
                        <div class="perk-row"><span>{name} <span class="perk-val">+{amount}</span></span></div>
                      {/each}
                    </div>
                  {/if}
                </div>
              {/if}
            </div>
          {/if}
        {/if}
      </div>

    </div>
    {:else}
      <div class="analyze-wrap" in:fade={{ duration: 200 }}>
        <div class="analyze-hp-bar">
          <LevelBar protection={$result.stats.protection ?? 0} shield={$result.stats.shield ?? 0} hpThreshold={_dragonStateThreshold} />
        </div>
        {#await loadAnalyzer() then mod}
          {@const Analyzer = mod.default}
          <Analyzer />
        {/await}
      </div>
    {/if}



  <button bind:this={potionBtnEl} class="sg-potion-fab"
    class:sg-potion-fab--active={showPotionsDrawer || $build.potion1 || $build.potion2}
    on:click={() => {
      if (!showPotionsDrawer && potionBtnEl) {
        const r = potionBtnEl.getBoundingClientRect()
        const popW = 220
        const gap = 6
        const popH = 200
        let left = r.left
        if (left + popW > window.innerWidth - 8) left = window.innerWidth - popW - 8
        if (left < 8) left = 8
        // FAB sits at the bottom of the viewport: open upward when below would overflow
        const above = r.bottom + popH > window.innerHeight && r.top > popH
        potionPopPos = above
          ? { top: 'auto', bottom: `${window.innerHeight - r.top + gap}px`, left }
          : { top: `${r.bottom + gap}px`, bottom: 'auto', left }
      }
      showPotionsDrawer = !showPotionsDrawer
    }}>
    <span class="sg-potion-fab-icon"><i class="fa fa-flask" aria-hidden="true"></i></span>
    <span class="sg-potion-fab-label">Potions</span>
  </button>

  {#if showPotionsDrawer}
    <div class="sg-potion-popover" transition:fade={{ duration: 120 }}
      style="top:{potionPopPos.top}; bottom:{potionPopPos.bottom}; left:{potionPopPos.left}px">
      <div class="sg-potion-popover-head">
        <span class="sg-potion-popover-title">Potions</span>
        <button class="sg-potion-popover-close" on:click={() => showPotionsDrawer = false}><i class="fa fa-times" aria-hidden="true"></i></button>
      </div>
      <div class="sg-potion-toggle-list">
        {#each POTIONS as potion}
          {@const active = $build.potion1 === potion.name || $build.potion2 === potion.name}
          <button class="sg-potion-toggle-btn"
            class:sg-potion-toggle-btn--active={active}
            style="--pot-color: {potion.color}"
            on:click={() => {
              if (active) {
                if ($build.potion1 === potion.name) build.update(s => ({...s, potion1: ''}))
                else build.update(s => ({...s, potion2: ''}))
              } else if (!$build.potion1) {
                build.update(s => ({...s, potion1: potion.name}))
              } else if (!$build.potion2) {
                build.update(s => ({...s, potion2: potion.name}))
              }
            }}>
            <span class="sg-potion-toggle-dot" style="background: {potion.color}; opacity: {active ? 1 : .45}"></span>
            <span class="sg-potion-toggle-name">{potion.name}</span>
          </button>
        {/each}
      </div>
    </div>
  {/if}

  <Toast offsetTop={toastOffsetTop} />
</div> <style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  :global(body) { background: var(--bg); color: var(--ink); font-family: var(--font-body); min-height: 100vh; }

  .app { max-width: 1400px; margin: 0 auto; padding: 24px clamp(10px,3vw,32px) 60px; }



  .workspace { display:flex; flex-direction:column; gap:14px; }
  .analyze-hp-bar { display:flex; padding:0 4px 8px 4px; }

  .corruption-widget {
    margin-top: 6px;
    padding: 10px 12px;
    border-radius: 10px;
    background: linear-gradient(135deg, rgba(168,85,247,.08), rgba(168,85,247,.03));
    border: 1px solid rgba(168,85,247,.22);
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .corruption-head { display: flex; align-items: center; gap: 8px; }
  .corruption-head-text { display: flex; flex-direction: column; gap: 0; flex: 1; min-width: 0; }
  .corruption-title { font-size: .74rem; font-weight: 800; color: #c084fc; letter-spacing: .02em; }
  .corruption-sub { font-size: .6rem; color: var(--ink-muted); opacity: .55; font-style: italic; }
  .corruption-stepper {
    display: flex; align-items: center;
    background: var(--surface3); border: 1px solid rgba(168,85,247,0.2);
    border-radius: 7px; overflow: hidden; flex-shrink: 0;
    transition: border-color var(--transition-fast), box-shadow var(--transition-base);
  }
  .corruption-stepper:hover {
    border-color: rgba(168,85,247,0.35);
    box-shadow: 0 0 0 1px rgba(168,85,247,0.06);
  }
   .corruption-step-btn {
     width: 24px; height: 26px; display: flex; align-items: center; justify-content: center;
     background: rgba(168,85,247,.08); border: none; color: #c084fc;
     font-size: .85rem; font-weight: 700; cursor: pointer; line-height: 1;
     transition: background .12s; font-family: var(--font-body);
   }
   .corruption-step-btn:hover { background: rgba(168,85,247,.22); }
   .corruption-step-btn:active { background: rgba(168,85,247,.32); }
   .corruption-input {
     width: 42px; text-align: center; background: transparent;
     border: none; border-left: 1px solid rgba(168,85,247,.2); border-right: 1px solid rgba(168,85,247,.2);
     color: var(--ink); font-family: 'Courier New', monospace; font-size: .85rem; font-weight: 800;
     padding: 4px 0; -moz-appearance: textfield; appearance: textfield;
   }
   .corruption-input::-webkit-inner-spin-button,
   .corruption-input::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
   .corruption-input:focus { outline: none; background: rgba(168,85,247,.08); }
   .corruption-effects { display: flex; flex-wrap: wrap; gap: 6px; }
   .corruption-effect-chip {
     display: flex; align-items: center; gap: 5px;
     padding: 3px 9px; border-radius: 999px; font-size: .65rem; font-weight: 700; border: 1px solid;
   }
   .corruption-effect-chip--dur { background: rgba(168,85,247,.1); border-color: rgba(168,85,247,.28); color: #c084fc; }
   .corruption-effect-chip--dmg { background: rgba(248,113,113,.1); border-color: rgba(248,113,113,.28); color: var(--neg); }
   .ce-label { opacity: .7; text-transform: uppercase; letter-spacing: .06em; font-size: .58rem; }
   .ce-val { font-family: 'Courier New', monospace; font-weight: 800; }



  :global(.enchant-tooltip) {
    position:fixed; z-index:var(--z-toast);
    background: var(--glass-bg);
    border: 1px solid rgba(167,139,250,0.25);
    border-radius: var(--radius-sm);
    padding:10px 12px; max-width:260px;
    pointer-events:none;
    backdrop-filter: blur(16px) saturate(1.3);
    -webkit-backdrop-filter: blur(16px) saturate(1.3);
    box-shadow: 0 8px 32px rgba(0,0,0,0.5), 0 0 0 1px rgba(255,255,255,0.03);
  }
  :global(.enchant-tooltip p) { margin:0 0 4px; font-size:.76rem; color:var(--ink); line-height:1.45; }

  .panel {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 18px;
    transition: border-color var(--transition-base);
  }
  .panel:hover {
    border-color: var(--border-hover);
  }
  .panel-title {
    font-size: .8rem;
    text-transform: uppercase;
    letter-spacing: .14em;
    color: var(--ink-muted);
    font-weight: 700;
    margin-bottom: 14px;
  }
  .summary-panel {
    border-color: rgba(74,222,128,0.12);
    background: var(--surface2);
  }
  .summary-panel:hover {
    border-color: rgba(74,222,128,0.22);
  }
  .summary-title { color:var(--accent); }
  .summary-layout {
    display: flex;
    align-items: flex-start;
    gap: 12px;
  }

  .left-column {
    flex: 1 1 0;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 8px;
    overflow: visible;
  }

  .right-column {
    flex: 0 0 auto;
    width: 250px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  @media (max-width: 1020px) {
    .summary-layout {
      flex-direction: column;
    }
    .right-column {
      width: 100%;
    }
  }
  @media (max-width: 640px) {
    .left-column {
      width: 100%;
      min-width: 0;
      overflow: visible;
    }
    .summary-grid {
      grid-template-columns: repeat(10, minmax(45px, 1fr));
      min-width: 600px;
    }
    .summary-grid-wrap {
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      flex-shrink: 0;
    }
  }
  .summary-grid-wrap { overflow-x:auto; -webkit-overflow-scrolling:touch; padding: 4px; user-select:none; }
  .summary-grid { display:grid; grid-template-columns:repeat(10,minmax(45px,1fr)); gap:6px; }

  .sg-span10 { grid-column:span 10; }
  .sg-span3  { grid-column:span 3; }
  .sg-span2  { grid-column:span 2; }

  .sg-cell {
    border-radius:8px;
    padding:9px 11px;
    display:flex;
    flex-direction:column;
    gap:2px;
    min-height:80px;
    border:1px solid transparent;
    position:relative;
    align-self:stretch;
    transition: background-color var(--transition-fast), border-color var(--transition-fast), color var(--transition-fast), box-shadow var(--transition-fast), transform var(--transition-fast), opacity var(--transition-fast);
  }
  .sg-clickable { cursor:pointer; transition: transform var(--duration-fast) var(--ease-out), box-shadow var(--duration-fast) var(--ease-out), filter var(--duration-fast) var(--ease-out); }
  @media (hover: hover) and (pointer: fine) {
    .sg-clickable:hover { filter:brightness(1.1); transform:translateY(-2px); box-shadow:0 6px 20px rgba(0,0,0,0.35); }
  }
  .sg-cell.sg-empty {
    border: 1px dashed rgba(255,255,255,.12);
    filter: brightness(0.45) saturate(0.85);
  }
  .sg-clickable.sg-empty:hover { filter: brightness(0.6) saturate(0.95); }
  @media (hover: none) {
    .sg-cell.sg-empty { filter: saturate(0.55); }
  }
  .sg-cell.sg-empty .sg-value { color: var(--ink-dim); }
  .sg-empty .sg-value { color: var(--ink-muted); }
  [data-slot]:not(.sg-empty) { cursor:grab; }
  [data-slot]:not(.sg-empty):active { cursor:grabbing; }

  .sg-clear {
    position:absolute; top:5px; right:5px;
    width:20px; height:20px; border-radius:4px;
    background:rgba(248,113,113,.18); border:1px solid rgba(248,113,113,.3);
    color:var(--neg); font-size:.6rem; cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    transition:background .15s; line-height:1; padding:0;
  }
  .sg-clear:hover { background:rgba(248,113,113,.4); }

  .sg-ench-btn {
    position:absolute; bottom:5px; right:5px;
    width:20px; height:20px; border-radius:4px;
    background:rgba(167,139,250,.15); border:1px solid rgba(167,139,250,.25);
    color:var(--accent3); font-size:.65rem; cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s; line-height:1; padding:0;
  }
  .sg-ench-btn:hover { background:rgba(167,139,250,.3); border-color:var(--accent3); }
  .sg-ench-btn--active { background:rgba(167,139,250,.3); border-color:var(--accent3); }
  .sg-ench-btn--swap-source { background:rgba(251,191,36,.3); border-color:rgba(251,191,36,.8); }
  .sg-ench-btn--swap-target { background:rgba(74,222,128,.3); border-color:rgba(74,222,128,.8); }

  .sg-weapon { background:rgba(251,146,60,.08); border-color:rgba(251,146,60,.26); }
  .sg-armor  { background:rgba(74,222,128,.06); border-color:rgba(74,222,128,.18); }
  .sg-infusion { background:rgba(56,189,248,.06); border-color:rgba(56,189,248,.2); }
  .sg-blade  { background:rgba(251,146,60,.07); border-color:rgba(251,146,60,.22); }
  .sg-handle { background:rgba(52,211,153,.07); border-color:rgba(52,211,153,.22); }
  .sg-item   { background:rgba(167,139,250,.06); border-color:rgba(167,139,250,.18); }
  .sg-race   { background:rgba(56,189,248,.06); border-color:rgba(56,189,248,.18); }
  .sg-guild  { background:rgba(245,158,11,.07); border-color:rgba(245,158,11,.22); }
  .sg-monk-glove   { background:rgba(232,121,249,.07); border-color:rgba(232,121,249,.22); }
  .sg-monk-essence { background:rgba(129,140,248,.07); border-color:rgba(129,140,248,.22); }

  .sg-potion-fab {
    position: fixed; top: 16px; right: 24px; z-index: 800;
    display: flex; align-items: center; gap: 6px;
    padding: 10px 14px; border-radius: var(--radius-lg, 12px);
    background: rgba(168,85,247,.12);
    border: 1px solid rgba(168,85,247,.3);
    color: #c27aff; font-size: 13px; font-weight: 600;
    cursor: pointer; transition: background-color .15s ease, border-color .15s ease;
    box-shadow: 0 4px 20px rgba(0,0,0,.3), 0 0 0 1px rgba(255,255,255,.03);
    backdrop-filter: blur(8px);
  }
  .sg-potion-fab:hover { border-color: rgba(168,85,247,.5); background: rgba(168,85,247,.2); }
  .sg-potion-fab--active { border-color: rgba(168,85,247,.6); background: rgba(168,85,247,.24); }
  .sg-potion-fab-icon { font-size: 13px; color: #c27aff; }
  .sg-potion-fab-label { letter-spacing: .04em; }

  .sg-potion-popover {
    position: fixed; z-index: 800;
    width: 220px;
    max-height: calc(100dvh - 16px);
    overflow-y: auto;
    background: var(--surface2);
    border: 1px solid rgba(168,85,247,.3);
    border-radius: 10px;
    box-shadow: 0 8px 32px rgba(0,0,0,.45), 0 0 0 1px rgba(168,85,247,.08);
    padding: 12px;
    display: flex; flex-direction: column; gap: 6px;
  }
  .sg-potion-popover-head {
    display: flex; align-items: center; justify-content: space-between;
    padding-bottom: 8px; border-bottom: 1px solid rgba(168,85,247,.15);
    margin-bottom: 2px;
  }
  .sg-potion-popover-title { font-size: .7rem; text-transform: uppercase; letter-spacing: .12em; color: #a855f7; font-weight: 700; }
  .sg-potion-popover-close {
    background: none; border: none; color: var(--ink-muted); font-size: 14px; cursor: pointer; padding: 2px 6px; border-radius: 4px; line-height: 1;
  }
  .sg-potion-popover-close:hover { color: var(--ink); background: rgba(168,85,247,.1); }
  .sg-potion-toggle-list { display: flex; flex-direction: column; gap: 4px; }
  .sg-potion-toggle-btn {
    display: flex; align-items: center; gap: 8px;
    padding: 8px 10px; border-radius: 8px;
    background: rgba(30,30,40,.5); border: 1px solid rgba(168,85,247,.12);
    cursor: pointer; transition: background-color .15s ease, border-color .15s ease, color .15s ease, box-shadow .15s ease, transform .15s ease, opacity .15s ease; text-align: left;
    color: var(--ink-muted);
  }
  .sg-potion-toggle-btn:hover { border-color: rgba(168,85,247,.3); background: rgba(168,85,247,.08); }
  .sg-potion-toggle-btn--active { border-color: var(--pot-color); background: color-mix(in srgb, var(--pot-color) 12%, transparent); color: var(--ink); }
  .sg-potion-toggle-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; transition: background .15s ease; }
  .sg-potion-toggle-name { font-size: 12px; font-weight: 600; flex-shrink: 0; }

  .sg-selected {
    background: rgba(251,191,36,.3) !important;
    border-color: rgba(251,191,36,.8) !important;
  }
  .sg-valid-target {
    background: rgba(74,222,128,.3) !important;
    border-color: rgba(74,222,128,.7) !important;
  }
  .sg-clone-target {
    background: rgba(56,189,248,.25) !important;
    border-color: rgba(56,189,248,.7) !important;
  }
  .sg-drop-target {
    background: rgba(74,222,128,.4) !important;
    border-color: rgba(74,222,128,.9) !important;
    transform: scale(1.03);
  }
  .sg-drop-target.sg-clone-target {
    background: rgba(56,189,248,.35) !important;
    border-color: rgba(56,189,248,.9) !important;
  }
  .summary-grid.sg-armor-dragging .sg-cell:not(.sg-selected):not(.sg-valid-target):not(.sg-clone-target):not(.sg-drop-target):not(.sg-weapon):not(.sg-race):not(.sg-guild) {
    opacity: .35;
    cursor: not-allowed;
  }
  .summary-grid.sg-ring-dragging .sg-cell:not(.sg-selected):not(.sg-valid-target):not(.sg-clone-target):not(.sg-drop-target):not(.sg-weapon):not(.sg-race):not(.sg-guild) {
    opacity: .35;
    cursor: not-allowed;
  }

  .sg-label { font-size:.65rem; text-transform:uppercase; letter-spacing:.16em; font-weight:700; }
  .sg-weapon .sg-label { color:var(--weapon-blade); }
  .sg-armor  .sg-label { color:var(--accent); }
  .sg-infusion .sg-label { color:var(--infusion); }
  .sg-blade  .sg-label { color:var(--weapon-blade); }
  .sg-handle .sg-label { color:var(--weapon-handle); }
  .sg-item   .sg-label { color:var(--accent3); }
  .sg-race   .sg-label { color:var(--infusion); }
  .sg-guild  .sg-label { color:var(--accent2); }
  .sg-monk-glove   .sg-label { color:var(--monk-glove); }
  .sg-monk-essence .sg-label { color:var(--monk-essence); }

  .sg-value { font-size:.84rem; font-weight:700; color:var(--ink); line-height:1.2; }
  .sg-sub   { font-size:.67rem; color:var(--ink-muted); line-height:1.3; margin-top:1px; }
  .sg-ench  { font-size:.62rem; color:var(--accent3); margin-top:1px; }
  .sg-cd-row { display:flex; align-items:center; gap:4px; margin-top:3px; }
  .sg-cd-base { font-size:.65rem; color:var(--ink-muted); text-decoration:line-through; opacity:.45; }
  .sg-cd-arrow { font-size:.6rem; color:var(--ink-muted); opacity:.35; }
  .sg-cd-final { font-size:.8rem; font-weight:800; color:#34d399; }
  .sg-hitmiss { display:flex; align-items:center; gap:4px; margin-top:3px; }
  .sg-hm-btn { background:transparent; border:1px solid rgba(255,255,255,.07); border-radius:6px; padding:2px 8px; cursor:pointer; color:var(--ink-dim); font-family:var(--font-body); font-size:.62rem; font-weight:700; opacity:.62; transition: background-color .15s cubic-bezier(0.23,1,0.32,1), border-color .15s cubic-bezier(0.23,1,0.32,1), color .15s cubic-bezier(0.23,1,0.32,1), box-shadow .15s cubic-bezier(0.23,1,0.32,1), transform .15s cubic-bezier(0.23,1,0.32,1), opacity .15s cubic-bezier(0.23,1,0.32,1); }
  .sg-hm-btn:hover { border-color:rgba(255,255,255,.18); color:var(--ink-muted); opacity:.85; }
  .sg-hm-btn:active { transform: scale(0.97); }
  @media (prefers-reduced-motion: reduce) {
    .sg-hm-btn:active { transform: none; }
  }
  .sg-hm-btn--active { background:rgba(251,191,36,.12); border-color:rgba(251,191,36,.45); color:var(--weapon-combined); opacity:1; box-shadow:0 0 12px rgba(251,191,36,.14); }
  .sg-hm-btn--active:hover { border-color:rgba(251,191,36,.55); color:var(--weapon-combined); opacity:1; }

  .sg-weapon-inner { display:flex; align-items:flex-start; justify-content:space-between; gap:12px; width:100%; }
  .sg-weapon-left { display:flex; flex-direction:column; gap:2px; flex:1; min-width:0; }
  .shrine-inline { display:flex; flex-direction:column; align-items:flex-end; gap:4px; flex-shrink:0; }
  .shrine-btn-inline { display:flex; align-items:center; gap:5px; background:transparent; border:1px solid rgba(255,255,255,.07); border-radius:7px; padding:5px 10px; cursor:pointer; color:var(--ink-dim); font-family:var(--font-body); font-size:.72rem; font-weight:700; transition: background-color .15s cubic-bezier(0.23,1,0.32,1), border-color .15s cubic-bezier(0.23,1,0.32,1), color .15s cubic-bezier(0.23,1,0.32,1), box-shadow .15s cubic-bezier(0.23,1,0.32,1), opacity .15s cubic-bezier(0.23,1,0.32,1); white-space:nowrap; opacity:.62; }
  .shrine-btn-inline:hover { border-color:rgba(255,255,255,.18); color:var(--ink-muted); opacity:.85; }
  .shrine-btn-inline:active { transform: scale(0.97); }
  @media (prefers-reduced-motion: reduce) {
    .shrine-btn-inline:active { transform: none; }
  }
  .shrine-btn-inline--active { background:rgba(251,191,36,.12); border-color:rgba(251,191,36,.45); color:var(--weapon-combined); opacity:1; box-shadow:0 0 12px rgba(251,191,36,.14), inset 0 1px 0 rgba(255,255,255,.05); }
  .shrine-btn-inline--active:hover { border-color:rgba(251,191,36,.55); color:var(--weapon-combined); opacity:1; }
  .shrine-btn-inline--active .shrine-icon-sm { filter:drop-shadow(0 0 4px rgba(251,191,36,.5)); }
  .shrine-icon-sm { font-size:.85rem; }
  .shrine-label-sm { letter-spacing:.06em; }
  .shrine-state-sm { font-size:.65rem; opacity:.6; }
  .shrine-btn-inline--active .shrine-state-sm { opacity:1; font-weight:800; }
  .shrine-hint-sm { font-size:.6rem; color:var(--weapon-combined); }
.summary-stats {
  position: relative;
  background: linear-gradient(180deg, var(--surface2) 0%, var(--surface) 100%);
  border: 1px solid rgba(139,92,246,0.15);
  border-radius: 12px;
  padding: 0;
  display: flex;
  flex-direction: column;
  max-height: 354px;
  overflow-y: auto;
  overscroll-behavior: contain;
  transition: border-color var(--transition-base), box-shadow var(--transition-smooth);
  scrollbar-width: thin;
  scrollbar-color: rgba(139,92,246,0.4) transparent;
  order: -1;
}
.summary-stats:hover {
  border-color: rgba(139,92,246,0.3);
}
.summary-stats::-webkit-scrollbar { width: 12px; }
.summary-stats::-webkit-scrollbar-track { background: transparent; }
.summary-stats::-webkit-scrollbar-thumb {
  background: linear-gradient(180deg, #8b5cf6, #6366f1);
  border-radius: 999px;
  border: 3px solid transparent;
  background-clip: padding-box;
}
.summary-stats::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(180deg, #a78bfa, #818cf8);
  border: 3px solid transparent;
  background-clip: padding-box;
}
.ss-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: var(--surface2);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  -webkit-mask-image: none;
  mask-image: none;
  font-size: .6rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: .2em;
  color: var(--accent3);
  padding: 12px 16px 8px;
  margin: 0;
  border-bottom: 1px solid rgba(139,92,246,.2);
  box-shadow: 0 2px 12px rgba(0,0,0,.35);
  display: flex;
  align-items: center;
  gap: 6px;
}
.ss-header::before {
  content: '◈';
  font-size: .55rem;
  opacity: .45;
}

.ss-section {
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 8px 12px 16px;
}
  .ss-header { font-size:.62rem; text-transform:uppercase; letter-spacing:.16em; color:var(--ink-muted); font-weight:700; padding-bottom:6px; border-bottom:1px solid var(--border); margin-bottom:2px; }
  .ss-section { display:flex; flex-direction:column; gap:2px; }
  .ss-row { display:flex; justify-content:space-between; align-items:center; gap:8px; padding:3px 5px; border-radius:4px; font-size:.75rem; transition:background .1s; }
  .ss-row:hover { background:var(--surface3); }
  .ss-key { color:var(--ink-muted); }
  :global(.ss-val) { font-weight:700; color:var(--accent); white-space:nowrap; }
  :global(.ss-val.neg) { color:var(--neg); }
  .swap-mode-banner {
    display:flex; align-items:center; gap:10px; padding:10px 14px; margin-bottom:10px;
    background:rgba(251,191,36,0.08);
    border:1px solid rgba(251,191,36,0.35); border-radius:10px;
    animation:swap-banner-slide .25s ease-out;
  }
  .swap-mode-icon { font-size:1.1rem; color:rgba(251,191,36,0.9); }
  .swap-mode-text { font-size:.72rem; color:var(--text); flex:1; }
  .swap-mode-text strong { color:rgba(251,191,36,1); }
  .swap-mode-cancel {
    font-size:.65rem; padding:4px 10px; border-radius:6px; border:1px solid rgba(239,68,68,0.3);
    background:rgba(239,68,68,0.1); color:rgba(239,68,68,0.9); cursor:pointer;
    transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s;
  }
  .swap-mode-cancel:hover { background:rgba(239,68,68,0.2); border-color:rgba(239,68,68,0.5); }
  @keyframes swap-banner-slide { from{opacity:0;transform:translateY(-6px)} to{opacity:1;transform:translateY(0)} }
  .inline-enchant-panel {
    margin-top:10px;
    background: rgba(167,139,250,0.04);
    border:1px solid rgba(167,139,250,0.2);
    border-radius:10px; padding:12px 14px;
    animation: iepSlide .2s cubic-bezier(0.4, 0, 0.2, 1);
    transition: border-color var(--transition-fast);
  }
  .inline-enchant-panel:hover {
    border-color: rgba(167,139,250,0.32);
  }
  @keyframes iepSlide { from{opacity:0;transform:translateY(-4px)} to{opacity:1;transform:translateY(0)} }

  .iep-header { display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:8px; margin-bottom:10px; }
  .iep-title { font-size:.72rem; text-transform:uppercase; letter-spacing:.16em; font-weight:700; color:var(--accent3); }
  .iep-cat-row { display:flex; align-items:center; gap:6px; flex-wrap:wrap; }
  .iep-cat-btn {
    padding:4px 11px; border-radius:6px; border:1px solid rgba(255,255,255,.1);
    background:var(--surface3); color:var(--ink-muted); font-size:.72rem; font-weight:700;
    cursor:pointer; transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s; letter-spacing:.04em;
  }
  .iep-cat-btn:hover { border-color:rgba(167,139,250,.35); color:var(--accent3); }
  .iep-cat-btn--active { background:rgba(167,139,250,.15); border-color:rgba(167,139,250,.4); color:var(--accent3); }
  .iep-cat-btn--asc.iep-cat-btn--active { background:rgba(251,191,36,.1); border-color:rgba(251,191,36,.35); color:var(--weapon-combined); }
  .iep-close-btn { width:24px; height:24px; border-radius:5px; border:1px solid var(--border); background:var(--surface3); color:var(--ink-muted); font-size:.7rem; cursor:pointer; display:flex; align-items:center; justify-content:center; transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s; }
  .iep-close-btn:hover { background:rgba(248,113,113,.15); color:var(--neg); border-color:rgba(248,113,113,.3); }

  .iep-slot-clear { flex-shrink:0; width:22px; height:22px; border-radius:5px; border:1px solid rgba(248,113,113,.25); background:rgba(248,113,113,.08); color:var(--neg); font-size:.58rem; cursor:pointer; display:flex; align-items:center; justify-content:center; transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s; padding:0; line-height:1; }
  .iep-slot-clear:hover { background:rgba(248,113,113,.25); border-color:rgba(248,113,113,.5); }

  .iep-swap-btn { align-self:center; flex-shrink:0; width:22px; height:22px; border-radius:5px; border:1px solid rgba(167,139,250,.2); background:rgba(167,139,250,.07); color:var(--accent3); font-size:.8rem; cursor:pointer; display:flex; align-items:center; justify-content:center; transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s; padding:0; line-height:1; margin:0 -2px; }
  .iep-swap-btn:hover { background:rgba(167,139,250,.2); border-color:rgba(167,139,250,.5); }

  .iep-slots { display:flex; flex-direction:column; gap:4px; }
  .iep-slot { display:flex; align-items:center; gap:6px; }
  .iep-slot-num { font-size:.65rem; font-weight:800; color:var(--accent3); width:14px; flex-shrink:0; opacity:.7; }
  .iep-excl-note { font-size:.72rem; color:var(--accent2); margin-top:8px; padding:6px 10px; background:rgba(245,158,11,.08); border:1px solid rgba(245,158,11,.2); border-radius:6px; }

.perks-panel {
  border-color: rgba(245,158,11,0.12);
  background: var(--surface2);
  padding: 0;
  overflow: hidden;
  transition: border-color var(--transition-base);
}
.perks-panel:hover {
  border-color: rgba(245,158,11,0.22);
}

.perks-tabs-header {
  display: flex; align-items: stretch;
  border-bottom: 1px solid var(--border);
  background: var(--surface2);
  border-radius: var(--radius) var(--radius) 0 0;
}

.perks-tab {
  display: flex; align-items: center; gap: 7px;
  padding: 11px 16px; background: none; border: none;
  color: var(--ink-muted); font-size: .75rem; font-weight: 700;
  letter-spacing: .08em; text-transform: uppercase; cursor: pointer;
  border-bottom: 2px solid transparent; margin-bottom: -1px;
  transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s; font-family: var(--font-body);
}
.perks-tab:hover { color: var(--ink); background: rgba(255,255,255,.03); }
.perks-tab--active { 
  color: var(--accent2); 
  border-bottom-color: var(--accent2); 
  background: rgba(245,158,11,.04); 
}

.perks-collapse-btn {
  margin-left: auto; padding: 0 14px; background: none; border: none;
  color: var(--ink-muted); font-size: .65rem; cursor: pointer; opacity: .5;
  transition: opacity .15s; font-family: var(--font-body);
}
.perks-collapse-btn:hover { opacity: 1; }

.perks-panel > div:not(.perks-tabs-header) { padding: 14px 18px; }


.boosts-layout { display: flex; flex-direction: column; gap: 14px; }

  .perk-count-badge { display:inline-flex; align-items:center; justify-content:center; width:18px; height:18px; border-radius:50%; background:rgba(245,158,11,.15); border:1px solid rgba(245,158,11,.25); color:var(--accent2); font-size:.6rem; font-weight:800; margin-left:6px; vertical-align:middle; }

  .perks-panel { border-color:rgba(245,158,11,.13); background:var(--surface2); }

  .perks-grid { display:flex; flex-direction:column; gap:6px; margin-top:10px; }

  .details-panel { padding:0; overflow:hidden; transition: border-color var(--transition-base); }
  .details-panel:hover {
    border-color: var(--border-hover);
  }
  .details-tabs-header {
    display:flex; align-items:stretch; gap:0;
    border-bottom:1px solid var(--border); background:var(--surface2);
    border-radius:var(--radius) var(--radius) 0 0;
  }
  .details-tab {
    display:flex; align-items:center; gap:8px;
    padding:11px 18px; background:none; border:none;
    color:var(--ink-muted); font-size:.78rem; font-weight:700;
    letter-spacing:.08em; text-transform:uppercase; cursor:pointer;
    border-bottom:2px solid transparent; margin-bottom:-1px;
    transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s; font-family:var(--font-body);
  }
  .details-tab:hover { color:var(--ink); background:rgba(255,255,255,.03); }
  .details-tab--active { color:var(--accent); border-bottom-color:var(--accent); background:rgba(74,222,128,.04); }
  .details-tab--active:nth-child(2) { color:var(--weapon-blade); border-bottom-color:var(--weapon-blade); background:rgba(251,146,60,.04); }
  .details-collapse-btn {
    margin-left:auto; padding:0 14px; background:none; border:none;
    color:var(--ink-muted); font-size:.65rem; cursor:pointer; opacity:.5;
    transition:opacity .15s; font-family:var(--font-body);
  }
  .details-collapse-btn:hover { opacity:1; }

  .details-panel > div:not(.details-tabs-header) { padding:16px 18px; }
  .detail-layout { display:flex; gap:10px; align-items:flex-start; }
  .identity-col { flex:0 0 200px; display:flex; flex-direction:column; gap:10px; }
  .gear-grid { flex:1; display:grid; grid-template-columns:repeat(auto-fill,minmax(190px,1fr)); gap:10px; align-items:start; }
  .slot-col { display:flex; flex-direction:column; }
  .inf-bridge { display:flex; align-items:center; gap:4px; padding:2px 12px; }
  .inf-bridge-line { flex:1; height:1px; background:var(--infusion-border); }
  .inf-bridge-icon { font-size:.6rem; color:var(--infusion); text-transform:uppercase; letter-spacing:.1em; }
  .detail-card {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    padding: 12px;
    display: flex; flex-direction: column; gap: 8px;
    transition: border-color var(--transition-fast), box-shadow var(--transition-base);
  }
  .detail-card:hover {
    border-color: var(--border-hover);
    box-shadow: var(--shadow-sm);
  }
  .detail-card--infusion {
    border-color: var(--infusion-border);
    background: var(--surface2);
  }
  .detail-card--infusion:hover {
    border-color: rgba(56,189,248,0.35);
  }
  .detail-head { display:flex; flex-direction:column; gap:2px; }
  .detail-type { font-size:.62rem; text-transform:uppercase; letter-spacing:.18em; color:var(--accent); font-weight:700; }
  .detail-type--infusion { color:var(--infusion); }
  .detail-name { font-size:.9rem; font-weight:600; color:var(--ink); }
  .detail-enchant-tags { display:flex; flex-wrap:wrap; gap:4px; margin-top:4px; }
  .enchant-tag { font-size:.65rem; font-weight:600; padding:2px 7px; border-radius:999px; background:rgba(167,139,250,.12); border:1px solid rgba(167,139,250,.25); color:var(--accent3); }
  .detail-desc { font-size:.78rem; color:var(--ink-muted); line-height:1.45; }
  .detail-extra { font-size:.75rem; color:var(--accent2); }
  .infusion-note { font-size:.65rem; color:var(--infusion); }

  .weapon-result-layout { display:grid; grid-template-columns:1fr auto 1fr auto 1fr; gap:10px; align-items:start; }
  .weapon-combined-card {
    background: linear-gradient(135deg, rgba(251,191,36,0.06), rgba(251,146,60,0.04));
    border: 1px solid rgba(251,191,36,0.18);
    border-radius: var(--radius-sm);
    padding: 12px;
    display: flex; flex-direction: column; gap: 8px;
    transition: border-color var(--transition-fast), box-shadow var(--transition-base);
  }
  .weapon-combined-card:hover {
    border-color: rgba(251,191,36,0.3);
  }
  .weapon-combined-card--monk {
    background: rgba(192,132,252,0.05);
    border-color: rgba(192,132,252,0.22);
  }
  .weapon-combined-card--monk:hover {
    border-color: rgba(192,132,252,0.35);
  }
  .weapon-combined-header { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; }
  .weapon-combined-left { display:flex; align-items:center; gap:8px; flex-wrap:wrap; }
  .weapon-combined-title { font-size:.72rem; text-transform:uppercase; letter-spacing:.16em; color:var(--weapon-combined); font-weight:700; }
  .monk-combined-title { color:var(--monk-combined) !important; }
  .weapon-combined-speed { font-size:.8rem; font-weight:700; color:var(--weapon-combined); background:rgba(251,191,36,.1); padding:3px 8px; border-radius:999px; border:1px solid rgba(251,191,36,.2); }
  .weapon-speed-race-bonus { font-size:.68rem; font-weight:600; padding:2px 8px; border-radius:999px; background:rgba(74,222,128,.1); border:1px solid rgba(74,222,128,.22); color:var(--accent); }
  .weapon-combine { display:flex; flex-direction:column; align-items:center; justify-content:flex-start; padding-top:20px; gap:6px; }
  .weapon-combine-line { width:1px; flex:1; min-height:20px; background:rgba(251,146,60,.25); }
  .weapon-combine-icon { font-size:1rem; color:var(--weapon-blade); opacity:.6; }
  .monk-combine-icon { color:var(--monk-glove) !important; }
  .weapon-card { display:flex; flex-direction:column; gap:8px; }
  .weapon-card--blade  { border-color:rgba(251,146,60,.22); }
  .weapon-card--handle { border-color:rgba(52,211,153,.22); }
  .weapon-card--glove  { border-color:rgba(232,121,249,.25); }
  .weapon-card--essence { border-color:rgba(129,140,248,.25); }
  .weapon-card--empty { border-style:dashed; opacity:.4; }
  .weapon-type-label { color:var(--weapon-blade) !important; }
  .weapon-type-label--handle { color:var(--weapon-handle) !important; }
  .monk-type-label { color:var(--monk-glove) !important; }
  .monk-type-label--essence { color:var(--monk-essence) !important; }
  .weapon-meta-row { display:flex; justify-content:space-between; align-items:center; padding:5px 8px; border-radius:5px; background:var(--surface3); font-size:.78rem; }
  .weapon-meta-label { color:var(--ink-muted); }
  .weapon-meta-val { font-weight:700; color:var(--accent2); }
  .weapon-section-label { font-size:.62rem; text-transform:uppercase; letter-spacing:.14em; color:var(--ink-muted); font-weight:700; margin-top:2px; }
  .damage-type-grid,.scaling-grid { display:flex; flex-wrap:wrap; gap:4px; }
  .damage-type-pill { display:flex; align-items:center; gap:4px; padding:3px 7px; border-radius:999px; background:rgba(251,146,60,.1); border:1px solid rgba(251,146,60,.2); font-size:.7rem; transition: background var(--duration-fast) var(--ease-out), border-color var(--duration-fast) var(--ease-out), box-shadow var(--duration-fast) var(--ease-out); }
  .dt-name { color:var(--ink-muted); }
  .dt-val { font-weight:700; color:var(--weapon-blade); }
  .scaling-pill { display:flex; align-items:center; gap:4px; padding:3px 7px; border-radius:999px; background:rgba(167,139,250,.1); border:1px solid rgba(167,139,250,.2); font-size:.7rem; transition: background var(--duration-fast) var(--ease-out), border-color var(--duration-fast) var(--ease-out), box-shadow var(--duration-fast) var(--ease-out); }
  .sc-name { color:var(--ink-muted); }
  .sc-val { font-weight:700; color:var(--accent3); }
  .sc-val-old { font-size:.65rem; opacity:.35; text-decoration:line-through; color:var(--ink-muted); margin-right:2px; }
  .sc-val--new { color:var(--weapon-combined) !important; font-weight:800; }
  .scaling-pill--boosted { border-color:rgba(251,191,36,.3); background:rgba(251,191,36,.08); }

  .stat-list { display:flex; flex-direction:column; gap:4px; }
  .stat-row {
    display:flex; justify-content:space-between; align-items:center; gap:8px;
    padding:6px 8px; border-radius:6px; background:var(--surface3);
    font-size:.8rem;
    transition: background var(--transition-fast);
  }
  .stat-row:hover { background: var(--surface4); }
  .stat-row--infusion { background:rgba(56,189,248,0.04); }
  .stat-row--infusion:hover { background: rgba(56,189,248,0.08); }
  .stat-row--boosted { background:rgba(251,191,36,0.04); }
  .stat-row--boosted:hover { background: rgba(251,191,36,0.07); }
  .stat-val { font-weight:700; color:var(--accent); white-space:nowrap; }
  .stat-val.neg { color:var(--neg); }
  .stat-val--infusion { color:var(--infusion); }
  .stat-val-group { display:flex; align-items:center; gap:5px; }
  .stat-val-ghost { font-weight:400; opacity:.35; font-size:.72rem; text-decoration:line-through; color:var(--ink-muted) !important; }
  .stat-val--new { color:var(--weapon-combined) !important; font-weight:800; }
  .perk-list { display:flex; flex-direction:column; gap:4px; }
  .perk-row {
    display:flex; align-items:center; font-size:.82rem;
    padding:4px 6px; border-radius:5px;
    transition: background var(--transition-fast);
  }
  .perk-row:hover { background: rgba(255,255,255,0.02); }
  .perk-row--enchant { background:rgba(167,139,250,0.05); }
  .perk-row--enchant:hover { background: rgba(167,139,250,0.08); }
  .perk-val { font-weight:700; color:var(--accent2); white-space:nowrap; margin-left:3px; }
  .perk-val--enchant { color:var(--accent3); }
  .perk-card { display:flex; flex-direction:column; gap:2px; padding:4px 0; border-bottom:1px solid var(--border); }
  .perk-card:last-child { border-bottom:none; }
  .perk-name { font-weight:600; }
  .perk-desc { font-size:.74rem; color:var(--ink-muted); line-height:1.4; }

  .cdr-block {
    background: rgba(52,211,153,0.04);
    border: 1px solid rgba(52,211,153,0.15);
    border-radius: 7px;
    padding: 9px 11px;
    display: flex; flex-direction: column; gap: 5px;
    transition: border-color var(--transition-fast), box-shadow var(--transition-base);
  }
  .cdr-block:hover {
    border-color: rgba(52,211,153,0.28);
  }
  .cdr-block-header { display:flex; align-items:center; gap:5px; }
  .cdr-icon { font-size:.8rem; }
  .cdr-title { font-size:.62rem; text-transform:uppercase; letter-spacing:.16em; font-weight:700; color:#34d399; }
  .cdr-step { display:flex; justify-content:space-between; align-items:center; font-size:.75rem; padding:2px 4px; }
  .cdr-source { color:var(--ink-muted); }
  .cdr-dual-label { font-size:.65rem; font-weight:700; color:var(--ink-muted); opacity:.6; letter-spacing:.08em; text-transform:uppercase; }
  .cdr-mult { font-weight:700; color:#34d399; }
  .empty { color:var(--ink-muted); font-style:italic; font-size:.85rem; padding: 10px;}

  

  @media (max-width:1020px) {
    .summary-layout { grid-template-columns:1fr; }
  }
  @media (max-width:740px) {
    .weapon-result-layout { grid-template-columns:1fr auto 1fr; }
    .weapon-combined-card { grid-column:1/-1; }
    .weapon-combine--arrow { display:none; }
    .sg-weapon-inner { flex-direction:column; gap:8px; }
    .shrine-inline { align-items:flex-start; }
    .iep-slot { min-width:unset; }
  }
  @media (max-width:640px) {
    .weapon-result-layout { grid-template-columns:1fr; }
    .weapon-combine { flex-direction:row; padding-top:0; }
    .weapon-combine-line { width:40px; height:1px; min-height:unset; }
    .details-tab { padding:9px 12px; font-size:.7rem; }
  }
  @media (max-width:768px) {
    .detail-layout { flex-direction:column; }
    .identity-col { flex:none; width:100%; }
  }
  .sg-clickable:focus-visible { outline:2px solid var(--accent); outline-offset:2px; }
  .sg-upgrade-btn {
    display:inline-flex; align-items:center; justify-content:center;
    padding:1px 5px; border-radius:4px;
    background:rgba(251,191,36,.12); border:1px solid rgba(251,191,36,.22);
    color:var(--weapon-combined); font-size:.6rem; font-weight:800;
    cursor:pointer; transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s; line-height:1;
    width:fit-content; margin-top:2px;
  }
  .sg-upgrade-btn:hover { background:rgba(251,191,36,.25); }
  .sg-upgrade-btn--maxed {
    background:rgba(251,191,36,.22); border-color:rgba(251,191,36,.5);
  }
.wa-panel {
  order: 1;
  background: rgba(167,139,250,0.04);
  border: 1px solid rgba(167,139,250,0.18);
  border-radius: 12px;
  padding: 12px 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 100%;
  margin-top: 0;
  transition: border-color var(--transition-base);
}

.wa-panel:hover {
  border-color: rgba(167,139,250,0.32);
}

.wa-panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.wa-panel-title {
  font-size: .62rem;
  text-transform: uppercase;
  letter-spacing: .18em;
  font-weight: 700;
  color: var(--accent3);
}
.wa-selected {
  background: var(--surface3);
  border: 1px solid rgba(167,139,250,.18);
  border-radius: 8px;
  padding: 10px 12px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.wa-selected--invalid {
  border-color: rgba(248,113,113,.25);
  background: rgba(248,113,113,.04);
}

.wa-selected-top {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.wa-name {
  font-size: .9rem;
  font-weight: 700;
  color: var(--accent3);
  flex: 1;
  min-width: 0;
}

.wa-desc {
  font-size: .78rem;
  color: var(--ink-muted);
  line-height: 1.4;
}

.wa-stat-row {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: .76rem;
}
.wa-stat-key {
  color: var(--ink-muted);
  font-size: .67rem;
  text-transform: uppercase;
  letter-spacing: .1em;
  font-weight: 700;
  min-width: 52px;
}
.wa-stat-val {
  color: var(--ink);
  font-weight: 600;
}
.wa-stat-row--extra { margin-top: 1px; }
.wa-stat-val--extra {
  font-size: .72rem;
  color: var(--accent2);
  font-style: italic;
  font-weight: 400;
}
.damage-type-pill--highest {
  border-color: rgba(251,191,36,.4);
  background: rgba(251,191,36,.12);
}
.damage-type-pill--highest .dt-val {
  color: var(--weapon-combined);
  font-weight: 800;
}
.wa-highest-hint {
  font-size: .62rem;
  color: var(--ink-muted);
  opacity: .55;
  font-style: italic;
}

.wa-req-block {
  margin-top: 4px;
  padding: 8px 10px;
  background: rgba(248,113,113,.06);
  border: 1px solid rgba(248,113,113,.18);
  border-radius: 6px;
  display: flex;
  flex-direction: column;
  gap: 3px;
}
.wa-req-title {
  font-size: .62rem;
  text-transform: uppercase;
  letter-spacing: .12em;
  font-weight: 700;
  color: var(--neg);
  margin-bottom: 2px;
}
.wa-req-item {
  font-size: .74rem;
  color: var(--ink-muted);
}
.wa-req-item::before { content: '• '; color: var(--neg); opacity: .6; }

.wa-available-list {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.wa-avail-label {
  font-size: .6rem;
  text-transform: uppercase;
  letter-spacing: .14em;
  font-weight: 700;
  color: var(--ink-muted);
}
.wa-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
}
.wa-chip {
  font-size: .68rem;
  font-weight: 600;
  padding: 3px 9px;
  border-radius: 999px;
  border: 1px solid rgba(167,139,250,.2);
  background: rgba(167,139,250,.07);
  color: var(--sum-muted);
  cursor: pointer;
  transition: background-color .12s, border-color .12s, color .12s, box-shadow .12s, transform .12s, opacity .12s;
  font-family: var(--font-body);
}
.wa-chip:hover { border-color: rgba(167,139,250,.4); color: var(--accent3); }
.wa-chip--active {
  background: rgba(167,139,250,.14);
  border-color: rgba(167,139,250,.45);
  color: var(--accent3);
  font-weight: 700;
}
.wa-cd-old {
  text-decoration: line-through;
  opacity: .45;
  font-size: .6rem;
  margin-right: 2px;
}
.wa-cd-arrow {
  opacity: .4;
  margin: 0 2px;
  font-size: .6rem;
}
.damage-type-pill--boosted {
  border-color: rgba(251,191,36,.3);
  background: rgba(251,191,36,.08);
}
.dt-val-old {
  font-size: .6rem;
  opacity: .35;
  text-decoration: line-through;
  color: var(--ink-muted);
  margin-right: 2px;
}
.dt-val--boosted {
  color: var(--weapon-combined) !important;
  font-weight: 800;
}
.monk-perk-bonus {
  font-size: .62rem;
  color: var(--monk-glove);
  opacity: .7;
  margin-left: 4px;
  font-weight: 600;
}
.sg-draconic-rune-cell {
  background:
    linear-gradient(
      135deg,
      var(--draco-bg-1),
      var(--draco-bg-3)
    );
  border-color: var(--draco-border);
}

.sg-draconic-rune-cell .sg-label {
  color: var(--draco-text);
}

.draco-select-hint {
  font-size: .65rem;
  color: var(--draco-text);
  font-weight: 600;
  padding: 2px 8px;
  background: rgba(var(--draco-primary-rgb), .08);
  border: 1px solid rgba(var(--draco-primary-rgb), .20);
  border-radius: 999px;
  text-transform: none;
  letter-spacing: 0;
}

.sg-draconic-row {
  background:
    linear-gradient(
      135deg,
      var(--draco-bg-2),
      var(--draco-bg-3)
    );
  border-color: var(--draco-border);
  min-height: unset;
  padding: 10px 12px;
}

.sg-draconic-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}

.sg-draconic-hint {
  font-size: .62rem;
  color: var(--ink-muted);
  opacity: .5;
  font-style: italic;
}

.sg-draconic-colors {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.draco-color-btn {
  padding: 4px 11px;
  border-radius: 999px;
  font-size: .7rem;
  font-weight: 700;
  border: 1px solid var(--dc, var(--draco-primary));
  background:
    color-mix(
      in srgb,
      var(--dc, var(--draco-primary)) 12%,
      transparent
    );
  color: var(--dc, var(--draco-primary));
  cursor: pointer;
  font-family: var(--font-body);
  transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s;
  opacity: .55;
}

.draco-color-btn:hover {
  opacity: .85;
}

.draco-color-btn--active {
  opacity: 1;
  background:
    color-mix(
      in srgb,
      var(--dc, var(--draco-primary)) 25%,
      transparent
    );
  box-shadow:
    0 0 8px
    color-mix(
      in srgb,
      var(--dc, var(--draco-primary)) 40%,
      transparent
    );
}

.draconic-panel {
  border-color: rgba(var(--draco-primary-rgb), .20);
  background:
    linear-gradient(
      160deg,
      var(--surface) 60%,
      var(--draco-bg-4) 100%
    );
}

.draconic-panel-header {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 14px;
}

.draconic-panel-title {
  font-size: .72rem;
  text-transform: uppercase;
  letter-spacing: .16em;
  font-weight: 700;
  color: var(--draco-primary);
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}


.draconic-abilities {
  display: grid;
  grid-template-columns:
    repeat(auto-fit, minmax(220px, 1fr));
  gap: 10px;
}

.draconic-ability-card {
  background: var(--surface2);
  border: 1px solid var(--draco-border-soft);
  border-radius: var(--radius-sm);
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.draconic-ability-card--infusion {
  border-color: rgba(56,189,248,.20);
  background:
    linear-gradient(
      135deg,
      var(--surface2),
      rgba(56,189,248,.05)
    );
}

.draconic-ability-card--selectable {
  cursor: pointer;
  text-align: left;
  font-family: var(--font-body);
  width: 100%;
  transition:
    border-color .15s,
    background .15s,
    opacity .15s,
    transform .15s;
}

.draconic-ability-card--selectable:hover {
  border-color: var(--draco-border-strong);
  transform: translateY(-1px);
}

.draconic-ability-card--selected {
  border-color: var(--draco-primary) !important;
  background:
    linear-gradient(
      135deg,
      var(--draco-bg-1),
      var(--draco-bg-3)
    ) !important;
  box-shadow: var(--draco-shadow);
}

.draconic-ability-card--unselected {
  opacity: .55;
}

.draconic-ability-card--unselected:hover {
  opacity: .85;
}

.dab-header { display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:6px; }
.dab-name { font-size:.88rem; font-weight:700; color: var(--draco-text-strong); }
.dab-cds { display:flex; align-items:center; gap:5px; }
.dab-cd { font-size:.72rem; font-weight:700; padding:2px 8px; border-radius:999px; background:rgba(52,211,153,.12); border:1px solid rgba(52,211,153,.25); color:#34d399; }
.dab-cd-old { font-size:.62rem; color:var(--ink-muted); text-decoration:line-through; opacity:.4; }
.dab-cd-arrow { font-size:.6rem; color:var(--ink-muted); opacity:.35; }
.dab-duration { font-size:.65rem; color:var(--infusion); padding:2px 7px; background:rgba(56,189,248,.1); border:1px solid rgba(56,189,248,.2); border-radius:999px; }
.dab-stats { display:flex; flex-direction:column; gap:3px; }
:global(.dab-stat-row) { display:flex; align-items:center; gap:6px; font-size:.77rem; padding:3px 6px; border-radius:5px; background:var(--surface3); }
:global(.dab-stat-k) { color:var(--ink-muted); min-width:80px; font-size:.68rem; }
:global(.dab-stat-v) { font-weight:700; color:#c8c4ba; }
:global(.dab-stat-v--dmg) { color:var(--accent2); font-size:.95rem; }

:global(.dab-notes) { font-size:.68rem; color:var(--draco-text); opacity:.65; font-style:italic; line-height:1.4; letter-spacing:.02em; }

.drag-mode-toggle {
  display: inline-flex; gap: 2px; border-radius: 7px; padding: 2px;
  background: var(--surface3); border: 1px solid var(--border);
}
.drag-mode-btn {
  display: flex; align-items: center; gap: 5px;
  padding: 5px 10px; border-radius: 5px; border: none;
  background: transparent; color: var(--ink-muted);
  font-family: var(--font-body); font-size: .72rem; font-weight: 700;
  cursor: pointer; transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s;
  white-space: nowrap;
}
.drag-mode-btn:hover { background: rgba(255,255,255,.06); color: var(--ink); }
.drag-mode-btn--active {
  background: rgba(74,222,128,.15); color: var(--accent);
}
.drag-mode-btn i { font-size: .65rem; }

.cdr-mult--increase { color: var(--neg); }
.summary-title-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 6px;
}

.summary-actions {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 12px;
}


.heal-val{
  color:#7CFF8D;
  font-weight:700;
  display:flex;
  align-items:center;
  gap:6px;
}

.heal-label{
  color:#4ADE80;
  font-size:.75rem;
  font-weight:600;
  opacity:.9;
}
.sg-sub{
  white-space:normal;
  overflow-wrap:anywhere;
  line-height:1.15;
}

.cdr-toggle-row { display:flex; flex-wrap:wrap; gap:6px; margin-bottom:8px; }
.cdr-toggle-chip {
  font-size:.68rem; font-weight:700; padding:3px 10px; border-radius:999px;
  border:1px solid rgba(52,211,153,.3); background:rgba(52,211,153,.1); color:#34d399;
  cursor:pointer; font-family:var(--font-body); transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s;
}
.cdr-toggle-chip--off {
  border-color:rgba(248,113,113,.3); background:rgba(248,113,113,.08); color:var(--neg); opacity:.7;
}

@media (max-width: 640px) {
  .app { padding: 12px 10px 40px; }
  .sg-cell { padding: 8px 10px; min-height: 72px; }
  .summary-title-row { flex-direction: column; gap: 8px; }
  :global(.enchant-tooltip) { max-width: 200px; font-size: .72rem; }
}
@media (max-width: 480px) {
  .app { padding: 8px 6px 32px; }
  .panel { padding: 12px; }
  .sg-cell { min-height: 68px; padding: 6px 8px; }
  .sg-value { font-size: .76rem; }
  .sg-label { font-size: .6rem; }
  .summary-grid-wrap { overflow-x: auto; padding: 4px; user-select: none; }
  .summary-grid { min-width: 500px; }
}

/* Mobile overrides for share-card - ensure captured grid uses desktop layout */
:global(.share-card) .summary-grid {
  grid-template-columns: repeat(10, minmax(45px, 1fr)) !important;
  min-width: unset !important;
  width: 760px !important;
  padding: 0 !important;
  gap: 6px !important;
}

:global(.share-card) .sg-cell {
  padding: 9px 11px !important;
  min-height: 80px !important;
  border-radius: 8px !important;
  position: relative !important;
  align-self: stretch !important;
}

:global(.share-card) .sg-label {
  font-size: .65rem !important;
  text-transform: uppercase !important;
  letter-spacing: .16em !important;
  font-weight: 700 !important;
}

:global(.share-card) .sg-value {
  font-size: .84rem !important;
  font-weight: 700 !important;
  color: var(--ink) !important;
  line-height: 1.2 !important;
}

:global(.share-card) .sg-sub {
  font-size: .67rem !important;
  color: var(--ink-muted) !important;
  line-height: 1.3 !important;
  margin-top: 1px !important;
}

:global(.share-card) .sg-ench {
  font-size: .62rem !important;
  color: var(--accent3) !important;
  margin-top: 1px !important;
}

:global(.share-card) .sg-cell.sg-empty {
  border: 1px dashed rgba(255,255,255,.12) !important;
  filter: brightness(0.45) saturate(0.85) !important;
}

:global(.share-card) .sg-cell.sg-empty .sg-value {
  color: var(--ink-dim) !important;
}

:global(.share-card) .sg-clickable {
  cursor: pointer !important;
}

:global(.share-card) .sg-clickable:hover {
  filter: brightness(1.1) !important;
  transform: translateY(-2px) !important;
  box-shadow: 0 6px 20px rgba(0,0,0,0.35) !important;
}

:global(.share-card) .sg-clear {
  position: absolute !important;
  top: 5px !important;
  right: 5px !important;
  width: 20px !important;
  height: 20px !important;
  border-radius: 4px !important;
  background: rgba(248,113,113,.18) !important;
  border: 1px solid rgba(248,113,113,.3) !important;
  color: var(--neg) !important;
  font-size: .6rem !important;
  cursor: pointer !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  transition: background .15s !important;
  line-height: 1 !important;
  padding: 0 !important;
}

:global(.share-card) .sg-clear:hover {
  background: rgba(248,113,113,.4) !important;
}

:global(.share-card) .sg-ench-btn {
  position: absolute !important;
  bottom: 5px !important;
  right: 5px !important;
  width: 20px !important;
  height: 20px !important;
  border-radius: 4px !important;
  background: rgba(167,139,250,.15) !important;
  border: 1px solid rgba(167,139,250,.25) !important;
  color: var(--accent3) !important;
  font-size: .65rem !important;
  cursor: pointer !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s !important;
  line-height: 1 !important;
  padding: 0 !important;
}

:global(.share-card) .sg-ench-btn:hover {
  background: rgba(167,139,250,.3) !important;
  border-color: var(--accent3) !important;
}

:global(.share-card) .sg-ench-btn--active {
  background: rgba(167,139,250,.3) !important;
  border-color: var(--accent3) !important;
}

:global(.share-card) .sg-ench-btn--swap-source {
  background: rgba(251,191,36,.3) !important;
  border-color: rgba(251,191,36,.8) !important;
}

:global(.share-card) .sg-ench-btn--swap-target {
  background: rgba(74,222,128,.3) !important;
  border-color: rgba(74,222,128,.8) !important;
}

:global(.share-card) .sg-weapon {
  background: rgba(251,146,60,.08) !important;
  border-color: rgba(251,146,60,.26) !important;
}

:global(.share-card) .sg-armor {
  background: rgba(74,222,128,.06) !important;
  border-color: rgba(74,222,128,.18) !important;
}

:global(.share-card) .sg-infusion {
  background: rgba(56,189,248,.06) !important;
  border-color: rgba(56,189,248,.2) !important;
}

:global(.share-card) .sg-blade {
  background: rgba(251,146,60,.07) !important;
  border-color: rgba(251,146,60,.22) !important;
}

:global(.share-card) .sg-handle {
  background: rgba(52,211,153,.07) !important;
  border-color: rgba(52,211,153,.22) !important;
}

:global(.share-card) .sg-item {
  background: rgba(167,139,250,.06) !important;
  border-color: rgba(167,139,250,.18) !important;
}

:global(.share-card) .sg-race {
  background: rgba(56,189,248,.06) !important;
  border-color: rgba(56,189,248,.18) !important;
}

:global(.share-card) .sg-guild {
  background: rgba(245,158,11,.07) !important;
  border-color: rgba(245,158,11,.22) !important;
}

:global(.share-card) .sg-monk-glove {
  background: rgba(232,121,249,.07) !important;
  border-color: rgba(232,121,249,.22) !important;
}

:global(.share-card) .sg-monk-essence {
  background: rgba(129,140,248,.07) !important;
  border-color: rgba(129,140,248,.22) !important;
}

:global(.share-card) .sg-clickable.sg-empty:hover {
  filter: brightness(0.6) saturate(0.95) !important;
}

:global(.share-card) .sg-empty .sg-value {
  color: var(--ink-muted) !important;
}

:global(.share-card) .sg-cell.sg-armor-dragging .sg-cell:not(.sg-selected):not(.sg-valid-target):not(.sg-clone-target):not(.sg-drop-target):not(.sg-weapon):not(.sg-race):not(.sg-guild) {
  opacity: .35 !important;
  cursor: not-allowed !important;
}

:global(.share-card) .sg-cell.sg-ring-dragging .sg-cell:not(.sg-selected):not(.sg-valid-target):not(.sg-clone-target):not(.sg-drop-target):not(.sg-weapon):not(.sg-race):not(.sg-guild) {
  opacity: .35 !important;
  cursor: not-allowed !important;
}

:global(.share-card) .sg-selected {
  background: rgba(251,191,36,.3) !important;
  border-color: rgba(251,191,36,.8) !important;
}

:global(.share-card) .sg-valid-target {
  background: rgba(74,222,128,.3) !important;
  border-color: rgba(74,222,128,.7) !important;
}

:global(.share-card) .sg-drop-target {
  background: rgba(74,222,128,.4) !important;
  border-color: rgba(74,222,128,.9) !important;
  transform: scale(1.03) !important;
}

:global(.share-card) .sg-drop-target.sg-clone-target {
  background: rgba(56,189,248,.35) !important;
  border-color: rgba(56,189,248,.9) !important;
}

:global(.share-card) .sg-label.sg-weapon { color: var(--weapon-blade) !important; }
:global(.share-card) .sg-label.sg-armor { color: var(--accent) !important; }
:global(.share-card) .sg-label.sg-infusion { color: var(--infusion) !important; }
:global(.share-card) .sg-label.sg-blade { color: var(--weapon-blade) !important; }
:global(.share-card) .sg-label.sg-handle { color: var(--weapon-handle) !important; }
:global(.share-card) .sg-label.sg-item { color: var(--accent3) !important; }
:global(.share-card) .sg-label.sg-race { color: var(--infusion) !important; }
:global(.share-card) .sg-label.sg-guild { color: var(--accent2) !important; }
:global(.share-card) .sg-label.sg-monk-glove { color: var(--monk-glove) !important; }
:global(.share-card) .sg-label.sg-monk-essence { color: var(--monk-essence) !important; }

:global(.share-card) .sg-upgrade-btn {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  padding: 1px 5px !important;
  border-radius: 4px !important;
  background: rgba(251,191,36,.12) !important;
  border: 1px solid rgba(251,191,36,.22) !important;
  color: var(--weapon-combined) !important;
  font-size: .6rem !important;
  font-weight: 800 !important;
  cursor: pointer !important;
  transition: background-color .15s, border-color .15s, color .15s, box-shadow .15s, transform .15s, opacity .15s !important;
  line-height: 1 !important;
  width: fit-content !important;
  margin-top: 2px !important;
}

:global(.share-card) .sg-upgrade-btn:hover {
  background: rgba(251,191,36,.25) !important;
}

:global(.share-card) .sg-upgrade-btn--maxed {
  background: rgba(251,191,36,.22) !important;
  border-color: rgba(251,191,36,.5) !important;
}

.share-summary-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 20px;
  background: rgba(74,222,128,.08);
  border: 1px solid rgba(74,222,128,.2);
  border-radius: 8px;
  color: #4ade80;
  font-family: var(--font-body);
  font-size: .78rem;
  font-weight: 700;
  letter-spacing: .06em;
  text-transform: uppercase;
  cursor: pointer;
  transition: all .15s ease;
  margin-bottom: 12px;
}

.share-summary-btn:hover {
  background: rgba(74,222,128,.14);
  border-color: rgba(74,222,128,.4);
}

.share-summary-btn:active {
  transform: scale(0.97);
}

:global(.grid-action-badge) {
  position: fixed; z-index: 10000; pointer-events: none;
  transform: translateX(-50%) scale(1);
  padding: 5px 14px; border-radius: 20px;
  font-family: var(--font-display, system-ui); font-size: .72rem; font-weight: 800;
  letter-spacing: .06em; text-transform: uppercase;
  color: #fff; white-space: nowrap;
  box-shadow: 0 4px 20px rgba(0,0,0,.4), 0 0 0 1px rgba(255,255,255,.15);
  transition: opacity .18s ease, transform .18s ease;
  opacity: 0; transform: translateX(-50%) scale(0.7);
  backdrop-filter: blur(6px);
}
:global(.grid-action-badge--clone) {
  background: linear-gradient(135deg, rgba(56,189,248,.92), rgba(99,102,241,.88));
  box-shadow: 0 4px 20px rgba(56,189,248,.4), 0 0 0 1px rgba(56,189,248,.3);
}
:global(.grid-action-badge--swap) {
  background: linear-gradient(135deg, rgba(74,222,128,.92), rgba(34,197,94,.88));
  box-shadow: 0 4px 20px rgba(74,222,128,.4), 0 0 0 1px rgba(74,222,128,.3);
}
:global(.grid-action-badge--move) {
  background: linear-gradient(135deg, rgba(251,191,36,.92), rgba(245,158,11,.88));
  box-shadow: 0 4px 20px rgba(251,191,36,.4), 0 0 0 1px rgba(251,191,36,.3);
}
@keyframes badgePop {
  0% { transform: translateX(-50%) scale(0.5); opacity: 0; }
  60% { transform: translateX(-50%) scale(1.12); opacity: 1; }
  100% { transform: translateX(-50%) scale(1); opacity: 1; }
}

/* ── Unslop pass: quiet chrome, neutral surfaces, one accent ── */
.app {
  max-width: 1320px;
  padding: 20px clamp(12px, 3vw, 28px) 48px;
}
.workspace { gap: 12px; }

.panel {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-xl);
  padding: 20px;
}
.panel:hover { border-color: var(--border); }
.panel-title {
  font-size: .9rem;
  font-weight: 600;
  letter-spacing: 0;
  text-transform: none;
  color: var(--ink);
  margin: 0;
}
.summary-panel {
  background: var(--surface);
  border-color: var(--border);
}
.summary-panel:hover { border-color: var(--border); }
.summary-title { color: var(--accent); }
.summary-title-row { margin-bottom: 12px; }

.summary-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin-bottom: 14px;
}
.share-summary-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin: 0 0 0 auto;
  padding: 6px 12px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border);
  background: transparent;
  color: var(--ink-muted);
  font-family: var(--font-body);
  font-size: .74rem;
  font-weight: 500;
  letter-spacing: 0;
  text-transform: none;
  cursor: pointer;
  transition: background-color var(--transition-fast), color var(--transition-fast), border-color var(--transition-fast);
}
.share-summary-btn:active { transform: none; }
.share-summary-btn:hover {
  background: var(--surface3);
  border-color: var(--border-hover);
  color: var(--ink);
}
.share-summary-btn:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.drag-mode-toggle {
  display: inline-flex;
  gap: 2px;
  padding: 2px;
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  background: var(--surface2);
}
.drag-mode-btn {
  border: none;
  background: transparent;
  border-radius: var(--radius-xs);
  padding: 4px 10px;
  color: var(--ink-muted);
  font-family: var(--font-body);
  font-size: .74rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color var(--transition-fast), color var(--transition-fast);
}
.drag-mode-btn:hover { color: var(--ink); }
.drag-mode-btn--active {
  background: var(--surface4);
  color: var(--ink);
}

.summary-grid-wrap { padding: 0; }
.summary-grid { gap: 6px; }

.sg-cell {
  min-height: 76px;
  padding: 10px 12px;
  gap: 3px;
  border-radius: var(--radius-md);
  border: 1px solid var(--border);
  background: var(--surface3);
  box-shadow: none;
}
.sg-cell.sg-weapon { background: color-mix(in srgb, var(--weapon-blade) 14%, var(--surface)); border-color: color-mix(in srgb, var(--weapon-blade) 28%, var(--border)); box-shadow: inset 3px 0 0 rgba(217,138,85,.65); }
.sg-cell.sg-armor { background: color-mix(in srgb, var(--weapon-handle) 13%, var(--surface)); border-color: color-mix(in srgb, var(--weapon-handle) 26%, var(--border)); box-shadow: inset 3px 0 0 rgba(95,191,154,.6); }
.sg-cell.sg-infusion { background: color-mix(in srgb, var(--infusion) 14%, var(--surface)); border-color: color-mix(in srgb, var(--infusion) 28%, var(--border)); box-shadow: inset 3px 0 0 rgba(88,166,216,.6); }
.sg-cell.sg-blade { background: color-mix(in srgb, var(--weapon-blade) 14%, var(--surface)); border-color: color-mix(in srgb, var(--weapon-blade) 28%, var(--border)); box-shadow: inset 3px 0 0 rgba(217,138,85,.65); }
.sg-cell.sg-handle { background: color-mix(in srgb, var(--weapon-handle) 13%, var(--surface)); border-color: color-mix(in srgb, var(--weapon-handle) 26%, var(--border)); box-shadow: inset 3px 0 0 rgba(95,191,154,.6); }
.sg-cell.sg-item { background: color-mix(in srgb, var(--accent3) 13%, var(--surface)); border-color: color-mix(in srgb, var(--accent3) 26%, var(--border)); box-shadow: inset 3px 0 0 rgba(142,166,200,.55); }
.sg-cell.sg-race { background: color-mix(in srgb, var(--accent3) 13%, var(--surface)); border-color: color-mix(in srgb, var(--accent3) 26%, var(--border)); box-shadow: inset 3px 0 0 rgba(142,166,200,.55); }
.sg-cell.sg-guild { background: color-mix(in srgb, var(--accent2) 14%, var(--surface)); border-color: color-mix(in srgb, var(--accent2) 28%, var(--border)); box-shadow: inset 3px 0 0 rgba(214,162,74,.6); }
.sg-cell.sg-monk-glove { background: color-mix(in srgb, var(--monk-glove) 14%, var(--surface)); border-color: color-mix(in srgb, var(--monk-glove) 28%, var(--border)); box-shadow: inset 3px 0 0 rgba(197,139,216,.6); }
.sg-cell.sg-monk-essence { background: color-mix(in srgb, var(--monk-essence) 14%, var(--surface)); border-color: color-mix(in srgb, var(--monk-essence) 28%, var(--border)); box-shadow: inset 3px 0 0 rgba(143,155,216,.6); }

.sg-cell.sg-empty {
  background: var(--surface2);
  border: 1px dashed var(--border-strong);
  box-shadow: none;
  filter: none;
}
.sg-cell.sg-clickable:hover {
  filter: brightness(1.06);
  transform: none;
  border-color: var(--border-hover);
  box-shadow: none;
}
.sg-cell.sg-weapon.sg-clickable:hover { box-shadow: inset 2px 0 0 rgba(217,138,85,.6); }
.sg-cell.sg-empty.sg-clickable:hover { background: var(--surface2); }

.sg-cell.sg-selected {
  border-color: var(--accent-dim);
  background: var(--surface4);
  box-shadow: inset 0 0 0 1px var(--accent-dim);
}
.sg-cell.sg-valid-target {
  border-color: var(--accent-dim);
  background: var(--surface3);
}
.sg-cell.sg-clone-target {
  border-color: var(--accent3);
  background: var(--surface3);
}
.sg-cell.sg-drop-target {
  border-color: var(--accent);
  outline: none;
  background: var(--surface4) !important;
  transform: none;
  box-shadow: inset 0 0 0 1px var(--accent);
}

.sg-cell .sg-label {
  font-size: .72rem;
  font-weight: 500;
  letter-spacing: 0;
  text-transform: none;
  color: var(--ink-muted);
}
.sg-label.sg-weapon, .sg-label.sg-blade { color: var(--weapon-blade); }
.sg-label.sg-armor, .sg-label.sg-handle { color: var(--weapon-handle); }
.sg-label.sg-infusion { color: var(--infusion); }
.sg-label.sg-item, .sg-label.sg-race { color: var(--accent3); }
.sg-label.sg-guild { color: var(--accent2); }
.sg-label.sg-monk-glove { color: var(--monk-glove); }
.sg-label.sg-monk-essence { color: var(--monk-essence); }
.sg-value { font-size: .86rem; font-weight: 500; color: var(--ink); }
.sg-cell.sg-empty .sg-value { color: var(--ink-dim); }
.sg-sub { font-size: .72rem; color: var(--ink-dim); }
.sg-ench { font-size: .7rem; color: var(--ink-muted); }

.sg-clear, .sg-ench-btn, .sg-upgrade-btn {
  color: var(--ink-dim);
  background: transparent;
  border: 1px solid transparent;
  border-radius: var(--radius-xs);
}
.sg-clear:hover { color: var(--neg); background: var(--surface2); }
.sg-ench-btn:hover { color: var(--ink); background: var(--surface2); border-color: var(--border); }
.sg-ench-btn--active { color: var(--accent); border-color: var(--accent-dim); background: var(--surface2); }
.sg-upgrade-btn { color: var(--ink-muted); font-family: var(--font-mono); font-size: .68rem; }
.sg-upgrade-btn--maxed { color: var(--accent); }

.shrine-btn-inline {
  border: 1px solid var(--border);
  background: var(--surface2);
  color: var(--ink-muted);
  border-radius: var(--radius-sm);
  box-shadow: none;
}
.shrine-btn-inline:hover { border-color: var(--border-hover); color: var(--ink); opacity: 1; }
.shrine-btn-inline--active,
.shrine-btn-inline--active:hover {
  background: color-mix(in srgb, var(--weapon-combined) 12%, transparent);
  border-color: color-mix(in srgb, var(--weapon-combined) 45%, transparent);
  color: var(--weapon-combined);
  box-shadow: none;
}
.shrine-btn-inline--active .shrine-icon-sm { filter: none; color: var(--weapon-combined); }
.shrine-label-sm { letter-spacing: 0; }
.shrine-state-sm { font-size: .68rem; color: var(--ink-dim); }
.shrine-btn-inline--active .shrine-state-sm { color: var(--weapon-combined); font-weight: 500; }
.shrine-hint-sm { font-size: .68rem; color: var(--ink-dim); }

.summary-stats {
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  scrollbar-color: rgba(255,255,255,.14) transparent;
  box-shadow: none;
}
.summary-stats:hover { border-color: var(--border); }
.summary-stats::-webkit-scrollbar { width: 8px; }
.summary-stats::-webkit-scrollbar-thumb {
  background: rgba(255,255,255,.14);
  border-radius: 999px;
  border: 2px solid transparent;
  background-clip: padding-box;
}
.summary-stats::-webkit-scrollbar-thumb:hover {
  background: rgba(255,255,255,.22);
  border: 2px solid transparent;
  background-clip: padding-box;
}
.ss-header {
  background: var(--surface2);
  backdrop-filter: none;
  -webkit-backdrop-filter: none;
  font-size: .78rem;
  font-weight: 600;
  text-transform: none;
  letter-spacing: 0;
  color: var(--ink-muted);
  padding: 10px 12px 8px;
  border-bottom: 1px solid var(--border);
  box-shadow: none;
}
.ss-header::before { content: none; }
.ss-section { padding: 6px 8px 12px; gap: 1px; }
.ss-row {
  padding: 4px 6px;
  border-radius: var(--radius-xs);
  font-size: .78rem;
}
.ss-row:hover { background: var(--surface3); }
.ss-key { color: var(--ink-muted); }
:global(.ss-val) { color: var(--ink); font-weight: 600; font-variant-numeric: tabular-nums; }
:global(.ss-val.neg) { color: var(--neg); }

.sg-potion-fab {
  top: auto;
  bottom: 20px;
  right: 20px;
  background: var(--surface2);
  border: 1px solid rgba(168,85,247,.28);
  color: var(--ink-muted);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-md);
  backdrop-filter: none;
}
.sg-potion-fab:hover,
.sg-potion-fab--active {
  background: color-mix(in srgb, #a855f7 12%, var(--surface2));
  border-color: rgba(168,85,247,.45);
  color: var(--ink);
}
.sg-potion-fab-icon { color: #c27aff; }
.sg-potion-fab--active .sg-potion-fab-icon { color: #c27aff; }
.sg-potion-fab-label { letter-spacing: 0; font-weight: 500; }
.sg-potion-popover {
  background: var(--surface);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-lg);
}
.sg-potion-popover-title { text-transform: none; letter-spacing: 0; color: var(--ink); font-size: .82rem; font-weight: 600; }
.sg-potion-popover-close:hover { background: var(--surface3); color: var(--ink); }
.sg-potion-toggle-btn { border-color: var(--border); background: var(--surface2); border-radius: var(--radius-sm); }
.sg-potion-toggle-btn:hover { border-color: var(--border-hover); background: var(--surface3); }

.details-tabs-header { border-bottom: 1px solid var(--border); gap: 2px; }
.details-tabs-header .details-tab {
  border: none;
  background: transparent;
  border-radius: 0;
  padding: 8px 12px;
  color: var(--ink-muted);
  font-size: .8rem;
  font-weight: 500;
  letter-spacing: 0;
  text-transform: none;
}
.details-tabs-header .details-tab:hover { color: var(--ink); }
.details-tabs-header .details-tab--active {
  color: var(--accent);
  background: color-mix(in srgb, var(--accent) 6%, transparent);
  box-shadow: inset 0 -2px 0 var(--accent);
}
.details-tabs-header .details-tab--active:nth-child(2) {
  color: var(--weapon-blade);
  background: color-mix(in srgb, var(--weapon-blade) 7%, transparent);
  box-shadow: inset 0 -2px 0 var(--weapon-blade);
}
.details-collapse-btn {
  color: var(--ink-muted);
  background: transparent;
  border: none;
  border-radius: var(--radius-sm);
  margin-left: auto;
}
.details-collapse-btn:hover { color: var(--ink); background: var(--surface3); }

.detail-card {
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
}
.detail-card.weapon-card--blade {
  background: color-mix(in srgb, var(--weapon-blade) 6%, var(--surface2));
  border-color: color-mix(in srgb, var(--weapon-blade) 30%, transparent);
}
.detail-card.weapon-card--handle {
  background: color-mix(in srgb, var(--weapon-handle) 6%, var(--surface2));
  border-color: color-mix(in srgb, var(--weapon-handle) 28%, transparent);
}
.detail-card.weapon-card--glove {
  background: color-mix(in srgb, var(--monk-glove) 6%, var(--surface2));
  border-color: color-mix(in srgb, var(--monk-glove) 30%, transparent);
}
.detail-card.weapon-card--essence {
  background: color-mix(in srgb, var(--monk-essence) 6%, var(--surface2));
  border-color: color-mix(in srgb, var(--monk-essence) 30%, transparent);
}
.detail-type {
  font-size: .72rem;
  font-weight: 500;
  letter-spacing: 0;
  text-transform: none;
  color: var(--accent);
}
.detail-name { font-size: .86rem; font-weight: 600; color: var(--ink); }
.detail-desc { font-size: .78rem; color: var(--ink-muted); line-height: 1.5; }
.stat-row { font-size: .78rem; }
.stat-row > span:first-child { color: var(--ink-muted); }
.stat-val { color: var(--accent); font-weight: 600; font-variant-numeric: tabular-nums; }
.detail-card--infusion {
  background: color-mix(in srgb, var(--infusion) 5%, var(--surface2));
  border-color: var(--infusion-border);
}
.inf-bridge-icon { color: var(--ink-dim); letter-spacing: 0; text-transform: none; }

.swap-mode-banner {
  background: var(--surface2);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
}
.swap-mode-icon, .swap-mode-text strong { color: var(--ink); }
.swap-mode-text { color: var(--ink-muted); font-size: .78rem; }
.inline-enchant-panel {
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
}
.inline-enchant-panel:hover { border-color: var(--border); }
.iep-title { text-transform: none; letter-spacing: 0; color: var(--ink); font-size: .82rem; font-weight: 600; }

.wa-panel { background: color-mix(in srgb, var(--accent3) 5%, var(--surface2)); border-color: color-mix(in srgb, var(--accent3) 22%, var(--border)); }
.wa-panel:hover { border-color: color-mix(in srgb, var(--accent3) 35%, var(--border)); }
.wa-panel-title { color: var(--accent3); font-size: .78rem; font-weight: 600; text-transform: none; letter-spacing: 0; }
.wa-chip { border-color: color-mix(in srgb, var(--accent3) 22%, var(--border)); background: color-mix(in srgb, var(--accent3) 8%, var(--surface3)); color: var(--ink-muted); }
.wa-chip:hover { border-color: color-mix(in srgb, var(--accent3) 40%, var(--border)); color: var(--ink); }
.wa-chip--active { background: color-mix(in srgb, var(--accent3) 16%, var(--surface3)); border-color: var(--accent3); color: var(--ink); }
.enchant-tag { background: color-mix(in srgb, var(--accent3) 12%, transparent); border-color: color-mix(in srgb, var(--accent3) 28%, transparent); color: var(--accent3); }
.scaling-pill { background: color-mix(in srgb, var(--accent3) 10%, var(--surface3)); border-color: color-mix(in srgb, var(--accent3) 24%, transparent); }
.scaling-pill.scaling-pill--boosted { background: color-mix(in srgb, var(--weapon-combined) 9%, transparent); border-color: color-mix(in srgb, var(--weapon-combined) 34%, transparent); }
.corruption-title { color: var(--ink); }
.corruption-effect-chip--dur { background: var(--surface3); border-color: var(--border); color: var(--ink-muted); }
.iep-cat-btn:hover { border-color: var(--border-hover); color: var(--ink); }
.iep-cat-btn--active { background: var(--surface4); border-color: var(--border-hover); color: var(--ink); }
.iep-swap-btn { background: var(--surface3); border-color: var(--border); color: var(--ink-muted); }
.iep-swap-btn:hover { background: var(--surface4); border-color: var(--border-hover); }
.perk-row--enchant { background: color-mix(in srgb, var(--accent3) 7%, transparent); }

@media (max-width: 640px) {
  .panel { padding: 16px; }
  .share-summary-btn { margin-left: 0; }
}
</style>
