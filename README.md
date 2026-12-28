# Odd Vector Out — the embeddings game

Five words appear. Four of them huddle together in embedding space; one has been exiled. There is no answer key: the Pollinations embedding model computes every word's vector live, and geometry decides which word is the outlier. Spot it before the timer runs out, and the reveal map shows you the truth.

**Play it:** https://marcus-mok-gh.github.io/odd-vector-out/

## How it plays

Each round shows five words. Four belong together by meaning — the way the embedding model sees it — and one doesn't. Click the exile (or press 1–5) within 20 seconds. Scoring is geometric: the true outlier is worth 100 points, near-outliers earn partial credit by rank (40 / 15 / 5 / 0), a correct pick adds a speed bonus, and streaks of three or more earn a bonus. Play free rounds endlessly, or run a 10-round game for a final score.

After every pick, the game reveals mean cosine similarity bars for all five words and a PCA scatter map of the five vectors, with the cluster's centre of mass marked. The lowest bar is the exile — geometry's verdict.

## How it works

Every word is embedded live via `POST /v1/embeddings` on Pollinations (default model `openai/text-embedding-3-small`, which is not paid-only, so the default experience runs on quest credit; larger models are selectable). The game scores each word by its mean cosine similarity to the other four; the most dissimilar word is the exile. Curated lineups are just word lists — the answer is always recomputed from the live vectors, so if the model disagrees with our intentions, the model wins. That is the game.

An "AI-invented lineup" button asks a chat model (`openai/gpt-5.4-nano`) for five words plus its intended exile; the vectors still have the final say, and the reveal tells you when they overruled the AI. The PCA map is computed in the browser with a Jacobi eigen-decomposition of the 5×5 Gram matrix. Sign-in is Pollinations Pay (`<polli-connect>`), so embedding calls are paid from the player's own balance. Without sign-in, a clearly labelled demo mode plays offline with seeded stand-in vectors. Pollinations is the only backend; everything runs in the browser.

## Honest limits

Embeddings reflect statistical meaning, not logic puzzles — some rounds are debatable, and the reveal shows exactly why the model chose as it did. Demo mode uses synthetic vectors and is labelled as such throughout.

Built for Pollinations quest #23936 ("A game played with embeddings").

<a href="https://pollinations.ai/?ref=badge"><img src="https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg" alt="Made with pollinations.ai" height="28" /></a>
