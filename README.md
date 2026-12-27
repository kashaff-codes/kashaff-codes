## Hi, I'm Kashaf 👋
AI engineer and founder of [Occuris AI](https://occuris.pages.dev). I build AI agents and the tests that prove they work: known-answer evals, conformance tests, and bug reproductions that catch silent failures.

### Main projects
- **[supabase-ai-eval](https://github.com/kashaff-codes/supabase-ai-eval)** – does Supabase's docs search make Claude answer better? 52 questions, 2,080 graded answers: Haiku 5.5 went from 75% to 94% fully right → [results](https://supabase-ai-eval.vercel.app)
- **[supalite-conformance](https://github.com/kashaff-codes/supalite-conformance)** – the same 83 supabase-js calls against Supabase and Supabase Lite. Found that no user can sign in after `lite upgrade`, with a tested repair → [report](https://kashaff-codes.github.io/supalite-conformance/)
- **[om-toolload](https://github.com/kashaff-codes/om-toolload)** – does an agent's memory keep the exact values its tools returned? Three pre-registered studies, and the fix on npm as [mastra-pinned-values](https://www.npmjs.com/package/mastra-pinned-values)

### Open-source contributions
- **supabase/supavisor #1051** – reproduced a silent lost-write bug and narrowed it to prepared statements; the cause was later traced to the postgres.js client, fixed in version 4 → https://github.com/supabase/supavisor/issues/1051
- **brianmgray/supabase-pool-bug-repro PR #1** (open) – narrowed the bug to the prepared-statement path with three probe scripts and a documented null result → https://github.com/brianmgray/supabase-pool-bug-repro/pull/1
- **olirice/supabase-lite PR #1** (open) – fixes case-sensitive LIKE and Postgres NULL ordering → https://github.com/olirice/supabase-lite/pull/1
- **olirice/supabase-lite #2** – reported silent wrong-data results found by my conformance kit → https://github.com/olirice/supabase-lite/issues/2
- **mastra-ai/mastra #28890** – filed benchmark findings on Observational Memory losing exact tool-output facts → https://github.com/mastra-ai/mastra/issues/28890

### Publication
A Known-Answer Audit for Deployed Measurement Systems (Zenodo, 2026) → https://doi.org/10.5281/zenodo.22395202

### Links
Portfolio: https://kashaff-codes.github.io/Portfolio/ · LinkedIn: https://linkedin.com/in/kashaffatimaa
