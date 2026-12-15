Backend engineer. I build APIs and services in TypeScript (NestJS), Go and Rust, and send fixes upstream when a library I use has a bug. Earlier work includes government and banking systems in PHP.

<p>
  <img src="https://github-readme-xietsunzao.vercel.app/api?username=xietsunzao&custom_title=Jefri%20Maruli&theme=dark&include_all_commits=true&count_private=true&show_icons=true&hide_border=true&hide_rank=true" alt="GitHub stats for Jefri Maruli" height="165">
  <img src="https://streak-stats.demolab.com/?user=xietsunzao&theme=dark&hide_border=true" alt="GitHub contribution streak" height="165">
</p>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=xietsunzao&theme=github_dark" alt="Contribution activity for the last year" width="720">

### Merged upstream

- [nestjs/nest#18874](https://github.com/nestjs/nest/pull/18874): async gRPC stream handlers hung instead of answering after the stream ended.
- [nestjs/swagger#4366](https://github.com/nestjs/swagger/pull/4366): enums declared with a type constructor were missing their `$ref`.
- [redis/go-redis#4530](https://github.com/redis/go-redis/pull/4530): blocking pop timeouts lost their fraction, so 500 ms went to Redis as 1 s.
- [laravel/rust-framework#912](https://github.com/laravel/rust-framework/pull/912): `search:import` skipped 700 of 1,200 rows when `indexed()` ordered the query.
- [ahmadrosid/nakama#653](https://github.com/ahmadrosid/nakama/pull/653): custom tool handlers could run arbitrary code on the server; they now run in an allowlisted subprocess. [4 more merged in nakama](https://github.com/ahmadrosid/nakama/pulls?q=is%3Apr+author%3Axietsunzao+is%3Amerged).

### Side project

**Drift** is a desktop studio where AI agents draw vector art for Adobe Stock. A lead agent splits each picture among up to 3 painter agents through a 7-tool MCP server written in Rust, and every drawing passes a quality gate before upload. Adobe Stock approval went from 65% to 87% after I moved my batches to it. Rust, Tauri 2, Svelte 5.

<img src="images/drift.png" alt="Drift's Batches page, a grid of vector art batches drawn by the agents" width="720">

### Badges

<a href="https://holopin.io/@xietsunzao"><img src="https://holopin.me/xietsunzao" alt="Holopin badges" width="480"></a>

Portfolio at [jefrimaruli.dev](https://www.jefrimaruli.dev), CV at [cv.jefrimaruli.dev](https://cv.jefrimaruli.dev/resume.pdf), and [LinkedIn](https://www.linkedin.com/in/jefri-maruli/).
