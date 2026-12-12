<script lang="ts">
  import { onMount } from 'svelte';
  import LevelBrowser from './lib/components/LevelBrowser.svelte';
  import LevelEditor from './lib/components/LevelEditor.svelte';
  import SiteHeader from './lib/site-kit/SiteHeader.svelte';
  import SiteFooter from './lib/site-kit/SiteFooter.svelte';

  type Mode = 'find' | 'library';
  let mode = $state<Mode>('find');

  function modeFromUrl(): Mode {
    if (typeof window === 'undefined') return 'find';
    const p = new URLSearchParams(window.location.search);
    // A `?level=` URL always means "show that level in the library".
    if (p.has('level')) return 'library';
    if (p.get('mode') === 'library') return 'library';
    return 'find';
  }

  function setMode(m: Mode) {
    if (mode === m) return;
    mode = m;
    if (typeof window === 'undefined') return;
    const p = new URLSearchParams(window.location.search);
    if (m === 'library') {
      p.set('mode', 'library');
    } else {
      // Find mode also gets an explicit URL marker so the toggle is unambiguous.
      p.set('mode', 'find');
      // Drop library-only params when switching to find mode.
      p.delete('group');
      p.delete('page');
      p.delete('level');
      p.delete('flip');
      p.delete('map');
    }
    const qs = p.toString();
    window.history.pushState(null, '', qs ? `?${qs}` : window.location.pathname);
  }

  onMount(() => {
    mode = modeFromUrl();
    const onpop = () => { mode = modeFromUrl(); };
    window.addEventListener('popstate', onpop);
    return () => window.removeEventListener('popstate', onpop);
  });
</script>

<SiteHeader
  projectName="Pet Detective"
  currentProjectId="pet-detective"
  projectHref="/pet-detective/"
  logoSrc="{import.meta.env.BASE_URL}personal-logo.svg"
/>
<main class="flex min-h-screen flex-col bg-[#f9fbff] text-gray-900 dark:bg-[#111827] dark:text-gray-100">
  <header class="px-4 sm:px-6 pt-1.5 pb-1 flex items-center justify-between max-w-5xl mx-auto w-full gap-3">
    <div class="flex items-center gap-3 min-w-0">
      <img src="{import.meta.env.BASE_URL}sprites/board/card.svg" alt="" class="w-10 h-10 sm:w-11 sm:h-11 shrink-0" />
      <h1 class="truncate text-base font-semibold text-gray-900 dark:text-gray-100 sm:text-xl">Pet Detective Solver</h1>
    </div>
    <div class="flex shrink-0 overflow-hidden rounded-lg border border-gray-300 text-xs dark:border-gray-700">
      <button
        class="px-3 py-1.5 transition-colors"
        class:bg-car={mode === 'find'}
        class:text-gray-950={mode === 'find'}
        class:text-gray-600={mode !== 'find'}
        class:dark:text-gray-300={mode !== 'find'}
        class:hover:text-gray-900={mode !== 'find'}
        class:dark:hover:text-white={mode !== 'find'}
        onclick={() => setMode('find')}
      >Find a level</button>
      <button
        class="border-l border-gray-300 px-3 py-1.5 transition-colors dark:border-gray-700"
        class:bg-car={mode === 'library'}
        class:text-gray-950={mode === 'library'}
        class:text-gray-600={mode !== 'library'}
        class:dark:text-gray-300={mode !== 'library'}
        class:hover:text-gray-900={mode !== 'library'}
        class:dark:hover:text-white={mode !== 'library'}
        onclick={() => setMode('library')}
      >Solution library</button>
    </div>
  </header>

  <section class="flex-1 px-4 sm:px-6 pb-6 max-w-5xl mx-auto w-full">
    {#if mode === 'library'}
      <LevelBrowser />
    {:else}
      <LevelEditor />
    {/if}
  </section>

  <aside class="mx-auto w-full max-w-3xl px-4 pb-6 sm:px-6" aria-labelledby="solver-note-heading">
    <div class="rounded-2xl border border-gray-200 bg-white p-5 shadow-sm dark:border-gray-700 dark:bg-gray-800">
      <h2 id="solver-note-heading" class="text-base font-bold text-gray-950 dark:text-white">Behind the solver</h2>
      <p class="mt-2 text-sm leading-6 text-gray-600 dark:text-gray-300">
        Lumosity notes that sufficiently large routing problems can become computationally intractable.
        This Rust solver checked all <span class="font-mono text-gray-800 dark:text-gray-200">2,558</span> shipped levels in
        <span class="font-mono text-gray-800 dark:text-gray-200">2.3&nbsp;seconds</span> on six cores.
        The game’s supplied route is already optimal for <span class="font-mono text-gray-800 dark:text-gray-200">2,504</span>
        of them—an impressive result. Of the remaining 54, 32 use one extra fuel and 22 use two.
      </p>
    </div>
  </aside>

  <article class="pd-guide mx-auto w-full max-w-3xl px-4 pb-10 sm:px-6 text-sm leading-relaxed text-gray-700 dark:text-gray-300" aria-labelledby="pd-guide-heading">
    <details class="guide-dd">
      <summary class="cursor-pointer px-4 py-2.5 font-semibold"><h2 id="pd-guide-heading">How to use the Pet Detective solver</h2></summary>
      <div class="guide-dd-body">
      <ol>
        <li><strong>Find a level:</strong> click the pets you see in your Pet Detective level onto the empty grid. After a few pets the solver recognises which of the 2,558 levels you are playing.</li>
        <li><strong>Watch the solution:</strong> the optimal route is animated step by step. It shows where the car goes, which pet it picks up and which house it drops it at.</li>
        <li><strong>Browse the solution library:</strong> open any level directly to see its shortest route and fuel count.</li>
      </ol>
      </div>
    </details>

    <details class="guide-dd">
      <summary class="cursor-pointer px-4 py-2.5 font-semibold"><h2>Pet Detective game rules</h2></summary>
      <div class="guide-dd-body">
      <p>Pet Detective is a route-planning puzzle game by Lumosity. You drive a car along the roads of a small town. Each lost pet has to be picked up and brought to its matching house. The car holds at most four pets, and every step along a road costs one unit of fuel. You win by returning every pet home before the fuel runs out, so the challenge is to find the shortest route.</p>
      </div>
    </details>

    <details class="guide-dd">
      <summary class="cursor-pointer px-4 py-2.5 font-semibold"><h2>Pet Detective tips</h2></summary>
      <div class="guide-dd-body">
      <ul>
        <li>Plan the whole route before you move. A detour to pick up a pet early often saves fuel later.</li>
        <li>Use all four seats: collecting several pets that live near each other is usually cheaper than delivering them one at a time.</li>
        <li>Drop pets off when you pass their house, so a seat is free for the next pet.</li>
      </ul>
      </div>
    </details>

    <h2>More puzzles and games</h2>
    <ul>
      <li><a href="/tango/">Tango game online</a>: free, unlimited sun and moon logic puzzles.</li>
      <li><a href="/durak-online/">Durak helper</a>: play the card game Durak online against AI or get the best move.</li>
      <li><a href="/practice-math/">Practice Math</a>: unlimited derivative and sine-wave exercises.</li>
    </ul>
  </article>

</main>
<SiteFooter
  projectName="Pet Detective"
  sourceHref="https://github.com/jorisperrenet/pet-detective"
  notice="Pet Detective, Lumosity, the Lumosity logo and all in-game artwork shown here are © Lumos Labs, Inc. All rights reserved. This is an independent, unaffiliated solver and visualiser—not the game."
/>

<style>
  .pd-guide h2 { margin-top: 1.75rem; margin-bottom: 0.5rem; font-size: 1.125rem; font-weight: 700; color: rgb(3 7 18); }
  .pd-guide p { margin-bottom: 0.75rem; }
  .pd-guide ol { list-style: decimal; padding-left: 1.25rem; margin-bottom: 0.75rem; }
  .pd-guide ul { list-style: disc; padding-left: 1.25rem; margin-bottom: 0.75rem; }
  .pd-guide li { margin-bottom: 0.35rem; }
  .pd-guide a { color: rgb(37 99 235); text-decoration: underline; text-underline-offset: 2px; }
  :global(.dark) .pd-guide h2 { color: rgb(255 255 255); }
  :global(.dark) .pd-guide a { color: rgb(147 197 253); }
  .pd-guide .guide-dd { margin-top: 0.75rem; border: 1px solid rgb(229 231 235); border-radius: 0.75rem; background: rgb(255 255 255 / 0.7); }
  .pd-guide .guide-dd summary h2 { display: inline; margin: 0; font-size: 1rem; }
  .pd-guide .guide-dd summary::marker { color: rgb(156 163 175); }
  .pd-guide .guide-dd-body { padding: 0 1rem 0.5rem; }
  :global(.dark) .pd-guide .guide-dd { border-color: rgb(55 65 81); background: rgb(31 41 55 / 0.6); }
</style>
