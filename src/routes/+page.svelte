<script lang="ts">
  import { draw } from 'svelte/transition';
  import { cubicOut } from 'svelte/easing';
  import { prefersReducedMotion } from 'svelte/motion';
  import { Circle, X as XIcon, RotateCcw } from 'lucide-svelte';
  import confetti from 'canvas-confetti';

  type Player = 'O' | 'X';
  type Cell = { player: Player; key: number } | null;

  const WIN_LINES = [
    [0, 1, 2], [3, 4, 5], [6, 7, 8], // 横
    [0, 3, 6], [1, 4, 7], [2, 5, 8], // 縦
    [0, 4, 8], [2, 4, 6] // 斜め
  ];

  // 読み上げで使う、マスとマークの呼び名
  const PLACES = ['左上', '上', '右上', '左', '真ん中', '右', '左下', '下', '右下'];
  const READING = { O: 'まる', X: 'ばつ' };

  // --- 状態（Svelte 5 Runes）---
  let cells = $state<Cell[]>(Array(9).fill(null));
  // 各プレイヤーが置いたマスを古い順に保持するキュー
  let queues = $state<{ O: number[]; X: number[] }>({ O: [], X: [] });
  let current = $state<Player>('O');
  let winner = $state<Player | null>(null);
  let winLine = $state<number[] | null>(null);
  let scores = $state<{ O: number; X: number }>({ O: 0, X: 0 });
  // 「スコアもリセット」で消したもの。次に勝負がつくまで「元に戻す」で戻せる
  let erased = $state.raw<{
    scores: { O: number; X: number };
    cells: Cell[];
    queues: { O: number[]; X: number[] };
    current: Player;
    winner: Player | null;
    winLine: number[] | null;
  } | null>(null);

  // マークごとのユニークキー（trantion を正しく発火させるため）
  let seq = 0;

  // 次に消える運命のマス：現在のプレイヤーが既に3つ置いている場合の「最も古いマーク」
  let doomed = $derived(
    !winner && queues[current].length === 3 ? queues[current][0] : -1
  );

  function findWin(board: Cell[]): { player: Player; line: number[] } | null {
    for (const line of WIN_LINES) {
      const [a, b, c] = line;
      const ca = board[a];
      if (ca && board[b]?.player === ca.player && board[c]?.player === ca.player) {
        return { player: ca.player, line };
      }
    }
    return null;
  }

  function place(i: number) {
    if (winner || cells[i]) return;

    const p = current;
    cells[i] = { player: p, key: seq++ };
    queues[p].push(i);

    // 4つ目を置いた瞬間、最も古いマークを盤面から消す
    if (queues[p].length > 3) {
      const oldest = queues[p].shift()!;
      cells[oldest] = null;
    }

    const result = findWin(cells);
    if (result) {
      winner = result.player;
      winLine = result.line;
      scores[result.player] += 1;
      erased = null;
      celebrate(result.player);
    } else {
      current = p === 'O' ? 'X' : 'O';
    }
  }

  // 盤面・履歴・手番を初期化（スコアは維持）
  function reset() {
    cells = Array(9).fill(null);
    queues = { O: [], X: [] };
    current = 'O';
    winner = null;
    winLine = null;
  }

  // スコアも含めて完全初期化
  function resetAll() {
    erased = { scores, cells, queues, current, winner, winLine };
    reset();
    scores = { O: 0, X: 0 };
  }

  // 消したスコアを戻す。リセットのあとにまだ置いていなければ、盤面も戻す
  function undoReset() {
    if (!erased) return;
    if (!cells.some(Boolean)) ({ cells, queues, current, winner, winLine } = erased);
    scores = erased.scores;
    erased = null;
  }

  function celebrate(p: Player) {
    const colors =
      p === 'O' ? ['#818cf8', '#a5b4fc', '#6366f1'] : ['#fb7185', '#fda4af', '#f43f5e'];
    // 動きを減らす設定では紙吹雪を出さない
    const disableForReducedMotion = true;
    confetti({ particleCount: 110, spread: 72, origin: { y: 0.62 }, colors, disableForReducedMotion });
    confetti({ particleCount: 60, spread: 100, startVelocity: 42, decay: 0.92, origin: { y: 0.7 }, colors, disableForReducedMotion });
  }

  // 線を引く・消す時間（ミリ秒）。動きを減らす設定では一瞬で切り替える
  const stroke = (duration: number, delay = 0) =>
    prefersReducedMotion.current ? { duration: 0 } : { duration, delay, easing: cubicOut };
</script>

{#snippet playerCard(p: Player)}
  {@const isO = p === 'O'}
  {@const active = current === p && !winner}
  {@const won = winner === p}
  <div
    class="flex flex-1 items-center gap-3 rounded-2xl border px-4 py-3 transition duration-300 {active || won
      ? isO
        ? 'border-indigo-400/60 bg-indigo-500/10 shadow-[0_0_30px_-10px] shadow-indigo-500/50'
        : 'border-rose-400/60 bg-rose-500/10 shadow-[0_0_30px_-10px] shadow-rose-500/50'
      : 'border-slate-700 bg-white/[0.02]'}"
  >
    <div class="grid h-9 w-9 shrink-0 place-items-center {isO ? 'text-indigo-300' : 'text-rose-300'}">
      {#if isO}
        <Circle size={22} strokeWidth={2.5} aria-hidden="true" />
      {:else}
        <XIcon size={24} strokeWidth={2.75} aria-hidden="true" />
      {/if}
    </div>
    <p class="flex min-w-0 flex-col">
      <span class="text-[13px] leading-tight text-slate-400">
        <span class="sr-only">{READING[p]}</span>{isO ? '先攻' : '後攻'}
      </span>
      <span class="font-display text-2xl font-semibold leading-none tabular-nums">
        {scores[p]}<span class="ml-1 font-body text-sm text-slate-300">勝</span>
      </span>
    </p>
  </div>
{/snippet}

<div
  class="page relative flex min-h-dvh flex-col gap-3.5 overflow-clip bg-slate-950 px-5 font-body text-slate-100 antialiased selection:bg-indigo-500/30 sm:gap-5"
>
  <!-- アンビエントグロー -->
  <div class="pointer-events-none absolute -left-32 -top-32 h-80 w-80 rounded-full bg-indigo-600/20 blur-[110px]"></div>
  <div class="pointer-events-none absolute -bottom-32 -right-32 h-80 w-80 rounded-full bg-rose-600/20 blur-[110px]"></div>
  <div
    class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_50%_-10%,rgba(99,102,241,0.10),transparent_55%)]"
  ></div>

  <a
    href="#main"
    class="btn absolute left-4 top-2 z-10 -translate-y-20 border-transparent bg-slate-100 text-slate-950 focus:translate-y-0"
  >
    本文へ
  </a>

  <!-- ヘッダー -->
  <header class="relative text-center">
    <h1 class="inline-flex items-baseline gap-3">
      <span
        class="bg-gradient-to-br from-white via-slate-200 to-indigo-300 bg-clip-text font-display text-4xl font-bold tracking-tight text-transparent sm:text-5xl"
      >
        ticae
      </span>
      <span class="text-sm font-medium text-slate-300 sm:text-base">消える三目並べ</span>
    </h1>
  </header>

  <main id="main" class="play relative mx-auto flex w-full max-w-[25.5rem] flex-col items-center gap-3.5 sm:gap-5">
    <p class="text-center text-[15px] leading-relaxed text-slate-300">
      それぞれの新しい3手だけが残る。<br />引き分けのない、無限の三目並べ。
    </p>

    <!-- 手番と勝敗（変わるたびに読み上げる） -->
    <p role="status" class="flex h-7 items-center gap-2 font-semibold {winner ? 'text-2xl' : 'text-lg'}">
      {#if (winner ?? current) === 'O'}
        <Circle size={20} strokeWidth={3} aria-hidden="true" class="text-indigo-300" />
      {:else}
        <XIcon size={24} strokeWidth={3} aria-hidden="true" class="text-rose-300" />
      {/if}
      <span><span class="sr-only">{READING[winner ?? current]}</span>{winner ? 'の勝ち！' : 'の番です'}</span>
      {#if doomed >= 0}
        <span class="sr-only">次に置くと、{PLACES[doomed]}の{READING[current]}が消えます</span>
      {/if}
    </p>

    <!-- 盤面 -->
    <div
      role="group"
      aria-label="盤面"
      class="board grid aspect-square w-full touch-manipulation select-none grid-cols-3 gap-2.5 rounded-[1.75rem] border border-white/5 bg-white/[0.02] p-2.5 backdrop-blur-sm"
    >
      {#each cells as cell, i (i)}
        {@const playable = !winner && !cell}
        {@const isDoomed = i === doomed}
        <!-- disabled にすると、置いた瞬間に選んでいる場所が失われるため aria-disabled で止める -->
        <button
          type="button"
          onclick={() => place(i)}
          aria-disabled={!playable}
          tabindex={playable ? 0 : -1}
          aria-label="{PLACES[i]}、{cell ? READING[cell.player] : '空き'}{isDoomed ? '、次に消える' : ''}"
          class="relative aspect-square rounded-2xl border font-semibold transition duration-200 active:duration-75 {winLine?.includes(i)
            ? winner === 'O'
              ? 'border-indigo-400 bg-indigo-500/15 shadow-[0_0_45px_-12px] shadow-indigo-500/70'
              : 'border-rose-400 bg-rose-500/15 shadow-[0_0_45px_-12px] shadow-rose-500/70'
            : playable
              ? 'cursor-pointer border-slate-500 bg-slate-800/50 hover:border-slate-300 hover:bg-slate-700/60 active:border-slate-200 active:bg-slate-600/60 motion-safe:active:scale-[0.97]'
              : 'cursor-default border-slate-700 bg-slate-900/40'}"
        >
          {#if cell?.player === 'O'}
            <svg
              viewBox="0 0 24 24"
              aria-hidden="true"
              class="mark -rotate-90 text-indigo-400 {isDoomed ? 'opacity-65 motion-safe:animate-doomed' : ''}"
            >
              <circle cx="12" cy="12" r="10" in:draw={stroke(320)} out:draw={stroke(240)} />
            </svg>
          {:else if cell}
            <svg
              viewBox="0 0 24 24"
              aria-hidden="true"
              class="mark text-rose-400 {isDoomed ? 'opacity-65 motion-safe:animate-doomed' : ''}"
            >
              <path d="M19 5 5 19" in:draw={stroke(180)} out:draw={stroke(240)} />
              <path d="m5 5 14 14" in:draw={stroke(180, 140)} out:draw={stroke(240)} />
            </svg>
          {/if}
          {#if isDoomed}
            <span class="absolute inset-x-0 bottom-1.5 text-xs leading-none text-slate-200 sm:bottom-3">次に消える</span>
          {/if}
        </button>
      {/each}
    </div>

    <!-- コントロール：勝負がついたら「もう一度」を主ボタンにする -->
    <button
      type="button"
      onclick={reset}
      class="btn group {winner
        ? 'border-transparent bg-slate-100 text-slate-950 hover:bg-white'
        : 'border-slate-500 bg-slate-800/50 text-slate-200 hover:border-slate-300 hover:text-white'}"
    >
      <RotateCcw
        size={18}
        aria-hidden="true"
        class="transition-transform duration-300 motion-safe:group-hover:-rotate-180"
      />
      {winner ? 'もう一度' : 'リセット'}
    </button>

    <!-- スコアボード（勝敗の記録） -->
    <section aria-labelledby="score" class="flex w-full flex-col items-center">
      <h2 id="score" class="sr-only">スコア</h2>
      <div class="flex w-full items-stretch gap-3">
        {@render playerCard('O')}
        {@render playerCard('X')}
      </div>
      <div class="flex items-center has-[button]:mt-2">
        <p role="status" class="text-sm text-slate-300">
          {#if erased}<span class="mr-3">スコアをリセットしました</span>{/if}
        </p>
        <!-- 押しても選んでいる場所が失われないよう、同じボタンのまま中身を替える -->
        {#if erased || scores.O > 0 || scores.X > 0}
          <button
            type="button"
            onclick={erased ? undoReset : resetAll}
            class="btn text-sm hover:text-white {erased
              ? 'border-slate-500 bg-slate-800/50 text-slate-200 hover:border-slate-300'
              : 'border-transparent text-slate-300'}"
          >
            {erased ? '元に戻す' : 'スコアもリセット'}
          </button>
        {/if}
      </div>
    </section>

    <!-- ルールのヒント（語の途中で折れないよう、文節ごとにまとめる） -->
    <p class="text-center text-[15px] leading-relaxed text-slate-400 [&>span]:inline-block">
      <span>置けるのは1人3つまで。</span><span>4つ目を置くと、</span><br /><span>いちばん古いマークが消えます。</span><br /><span>次に消えるマークは、</span><span>点滅でお知らせします。</span>
    </p>
  </main>
</div>
