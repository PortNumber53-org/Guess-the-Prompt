# Guess the Prompt

## Goal

Guess the Prompt is a browser game where players study an AI-generated image and try to guess the words of the prompt that created it. Each submitted word costs GUESS Coins from the player's wallet. Those coins grow the puzzle's prize pool, and the player who finds every prompt word wins most of the pool. The game combines visual puzzles, a coin economy, and a public leaderboard.

## Existing Features

- Image-based puzzle game with a horizontal puzzle selector and paginated puzzle loading.
- Server-side word checking that ignores case and punctuation and returns a match count plus partial or wrong feedback.
- Coin economy: each guessed word costs 1 coin, the cost moves to the puzzle prize pool, and a correct solve pays 70% of the pool to the winner and marks the puzzle solved.
- User accounts with register and login, bcrypt password hashing, and 72-hour JWT tokens.
- Per-user guess history and a global leaderboard of the top five coin holders.
- Coin bundles (100, 500, 1,250, and 3,000 coins) with Stripe Checkout, a webhook that checks the Stripe signature when a secret is set, and idempotent coin crediting.
- Solana payment option in the buy-coins screen with a server endpoint that records a transaction signature.
- Real-time WebSocket updates for new guesses and prize pool changes.
- Gallery page with prompt and tag search, status filter, prize sort, and infinite scroll, plus dark/light theme and a how-to-play page.
- CLI tooling (`guessapi`) with `serve`, `worker`, `scaffold`, `scaffold-images`, and cleanup commands that generate puzzles with Ollama and mflux and use RabbitMQ queues.
- Request rate limit of 30 requests per minute per user or IP and long-lived browser caching for generated images.

## Next Steps

- **Verify Solana payments on-chain**: Build the transaction in the browser with Phantom and verify the recipient, amount, and confirmation on the server before crediting coins. Today the server trusts the pasted signature.
- **Make the leaderboard real**: Replace mock win rate, avatar, and prompts-guessed values with data from guesses and solved puzzles. Credible rankings make competition meaningful.
- **Protect coin balances**: Check the balance and deduct coins in one database transaction, reject guesses that cost more than the wallet holds, and record every ledger entry. Today a wallet can go negative.
- **Harden auth and input handling**: Require a real JWT secret, validate the status filter with bound query parameters, and cap guess text length. This closes obvious abuse paths before a public launch.
- **Add daily puzzles and streaks**: Publish one featured puzzle per day with a countdown, result sharing, and streak rewards. A daily habit gives players a reason to return.
- **Add hints and word reveals**: Let players spend coins or earn hints for word length or a partial letter. Hints reduce early frustration and widen the audience.
- **Play with friends**: Add private puzzle rooms, invite links, and head-to-head score boards. Social play drives invites and retention.
- **Add an admin puzzle pipeline**: Provide an admin page and API to create puzzles, preview generated images, schedule them, and watch generation jobs. Operators can then run the game without CLI access.
- **Add automated tests and CI**: Cover guess scoring, payout math, Stripe webhook idempotency, and auth. Tests make payments and game rules safer to change.
