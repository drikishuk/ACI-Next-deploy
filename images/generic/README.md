# Generic Ai comparison images

Drop the "typical Ai tool" outputs here, then set `generic.src` for the matching entry in
`src/data/comparisons.ts` (and `genericResult.src` in `src/components/home/PromptMythBuster.vue`).

Produce each with a consumer tool (ChatGPT, Midjourney, …) from a one-line prompt based on the
same product brief as its ACi pair. Expected files:

- `rattan-garden.jpg`: pairs with `rattan-3`
- `beauty-serum.jpg`: pairs with `beauty-perfume`
- `bedroom.jpg`: pairs with `bensons-bed`
- `prompt-rattan.jpg`: the "just prompt it" result in PromptMythBuster
