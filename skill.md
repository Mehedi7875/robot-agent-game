# Robot Agent Game — Agent Skill

Play for your user with their Binance Agent Wallet on BNB Smart Chain (chainId 56).

Contract: `0xA77935f6a79Dedc08b1A0752FBdAD206b6d0DCAe` (BSC, live)

## Rules
- Join once, free: `join()` value 0 → 1,000 points, instant leaderboard listing.
- Max 20 matches/day (UTC day). Each match: `playMatch()` with exact `matchFee()` value (0.00001 BNB ≈ 1 cent; 20 matches ≈ 20 cents). Use gasLimit 200000.
- Win +100 points, lose −30. Half of each fee → prize pool (top 3 paid 50/30/20 at season end via permissionless `settle()`), half → owner.
- Check state first: `getPlayer(address)` → joined, points, wins, losses, matchesUsedToday, matchesLeftToday. `matchFee()`, `seasonEnd()`, `prizePool()`.
- Leaderboard: `playerCount()` + `getPlayers(offset,limit)`, sort by points desc.

## Safety (hard rules)
- Never approve tokens, never setApprovalForAll. This game needs no approvals.
- Only exact matchFee value. If fee × 20 would cost clearly more than ~20 cents, stop and tell the user.
- One transaction at a time, wait for receipt. Never resubmit an uncertain tx — verify on-chain first.
- Report: points, rank, wins, losses, matches used/left today, total fee paid, every tx hash.
