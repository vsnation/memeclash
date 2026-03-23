# MemeClash - Meme Battle Arena on BEAM

$CHAD vs $GIGA battle in 24-hour rounds on BEAM DEX. Losing team's treasury gets burned forever.

## How It Works

1. **Pick a side** — Buy $CHAD or $GIGA tokens through the dApp
2. **5% trade fee** goes to your team's treasury
3. **Every 24 hours** — the team with more DEX liquidity growth wins
4. **Loser's treasury** gets sold on DEX → BEAM → buys winner tokens → burned via BlackHole
5. **10% of BEAM** from burns auto-buys $FOMO → 50% burned, 50% to rewards
6. **Both treasuries burned** in draw rounds (no carryover)

## Token Details

| Token | Asset ID | Supply | Burned at Launch |
|-------|----------|--------|-----------------|
| $CHAD | 190 | 1,000,000,000 | 45% (450M) |
| $GIGA | 191 | 1,000,000,000 | 45% (450M) |

Both tokens have DEX pools seeded with 50,000 BEAM + 1M tokens each.

## Install in BEAM Wallet

1. Download `memeclash.dapp` from [Releases](https://github.com/vsnation/memeclash/releases)
2. Open BEAM Desktop Wallet
3. DApp Store → "Install DApp from file"
4. Select `memeclash.dapp`

## Contract

- **Contract ID:** `d753ecb032b59f95d83bda64d5ed67baecc78068428be0cfae44c4dc2e4b6282`
- **DEX Contract:** `729fe098d9fd2b57705db1a05a74103dd4b891f535aef2ae69b47bcfdeef9cbf`
- **BlackHole:** `5ab408982b148210e88f180114f10222a2235eafeede0a3a224fda0e523e17b7`

## Fee Structure

| Fee | Percentage | Destination |
|-----|-----------|-------------|
| Burn | 85% | Winner tokens → BlackHole |
| Checkpoint Caller | 5% | BEAM reward for running checkpoint |
| FOMO Buyback | 10% | Auto-buy FOMO → 50% burn / 50% admin |
| Trade Fee | 5% | Team treasury accumulation |

## Round Duration

- **1,440 blocks** (~24 hours)
- Automated checkpoint — anyone can call it after round ends
- New round auto-starts after checkpoint

## Links

- **BEAM Wallet:** [beam.mw](https://beam.mw)
- **Buy BEAM:** [buybeam.my](https://buybeam.my)
- **Light Wallet:** [github.com/vsnation/Beam-Light-Wallet](https://github.com/vsnation/Beam-Light-Wallet)

## License

MIT
