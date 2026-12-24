<script lang="ts">
  import { resolve } from '$app/paths';
</script>

<main
  class="grid min-h-dvh place-content-center justify-items-center gap-4 bg-slate-950 px-5 text-center font-body text-slate-100"
>
  <h1 class="text-2xl font-semibold">ページが見つかりません</h1>
  <p class="text-slate-300">アドレスを確かめるか、<br />下のボタンから遊んでください。</p>
  <a href={resolve('/')} class="btn border-transparent bg-slate-100 text-slate-950 hover:bg-white">盤面をひらく</a>
</main>
