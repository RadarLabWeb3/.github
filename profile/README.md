# Radar Lab

**A token launch platform on Solana where every token is born with its own social DeFi.**

Most launchpads stop once a token has a trading pool. On Radar Lab, a launch creates the token together with its own
DeFi economy, and that economy is built to grow through the people who share it. **VBC** is the platform token.

## How it works

1. **Launch** a token through a snapshot launch or a fair launch.
2. **DeFi comes with it.** Most of the supply is set aside as a long-term reward reserve, released over the years to
   the token's stakers, communities and liquidity providers.
3. **Share it.** Holders earn more by bringing in new holders, so every token spreads socially by design.

## Launch modes

- **Snapshot launch:** the creator publishes a snapshot list, and eligible wallets subscribe at one fixed price.
  Optional airdrops reach the community, and part of the proceeds funds a buyback-and-burn treasury.
- **Fair launch:** anyone buys equal lots at one fixed price, refunds are open until launch, and all proceeds go to
  liquidity.

Either way, everyone pays the same price, trading opens at the sale price, launch liquidity is locked permanently, and
the token's mint, freeze and metadata authorities are revoked. Launches are protected against sniping bots.

## Built-in social DeFi

- **Staking rewards** for holders who stake.
- **Community rewards** for holders who grow a community around the token.
- **Liquidity rewards** for liquidity providers, whose liquidity also boosts their staking and community rewards.
- **Trading fees that work for holders:** the token side is burned, and the SOL side goes to liquidity providers and
  their referrers.
- **One network for every token:** a wallet activates once, and its referral network carries over to every token
  launched on Radar Lab, so each new launch starts with a community that already exists.

## For developers and AI agents

- [`radarlab-sdk`](https://github.com/RadarLabWeb3/radarlab-sdk): Radar Lab for Node.js and AI agents, with the
  `radarlab` CLI. It reads on-chain state and builds unsigned transactions; it never holds keys.
- Agent skill: `npx skills add https://www.radarlab.dev/skill/SKILL.md`
- [llms.txt](https://www.radarlab.dev/llms.txt): the full rules in one page, for language models.

## Links

[Website](https://www.radarlab.dev) · [Tokenomics](https://www.radarlab.dev/tokenomics) · [SDK](https://github.com/RadarLabWeb3/radarlab-sdk)
