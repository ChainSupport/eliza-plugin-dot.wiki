# Let AI Truly Embrace Polkadot: `@chainsupport/eliza-polkadot-assethub`

## 1. Introduction: The Golden Intersection of AI and Blockchain
As AI reshapes our lives at exponential speed, developers are looking for products that better understand users and simplify every interaction. Polkadot, one of the most significant decentralized networks, is seeking its own path to merge deeply with AI. `@chainsupport/eliza-polkadot-assethub`, created by ChainSupport Labs, packages the core capabilities of Asset Hub—wallets, assets, messaging, and data—into an Eliza OS plugin. It equips Discord, Telegram, and game NPC scenarios with native on-chain functionality so that Polkadot can be used by mainstream AI agents and end users alike.

### Background Perspective
This month, NVIDIA’s market cap briefly surged to $5 trillion USD. We are witnessing AI grow at an exponential pace—year over year and even month over month—across both software and hardware. Perhaps next month, or perhaps next year, AI will completely change our way of life. At this pivotal moment, the real question is no longer whether to adopt AI, but how to make smarter use of AI so our products better understand users and streamline every interaction.

As one of the most important decentralized networks, Polkadot is taking on an increasingly vital role—not just as a technological innovator, but as an engine for new use cases. These innovations will shape Polkadot’s future. In the age of AI, maintaining technical leadership and visibility among AI developers is both a technical and strategic challenge for Polkadot.

### Why ElizaOS Matters
ElizaOS is an all-in-one, extensible platform for building and deploying AI applications. Whether you are creating advanced chatbots, autonomous agents for business automation, or intelligent NPCs for games, Eliza provides all the tools needed for rapid prototyping and scalable expansion. Its modular architecture, powerful CLI, and rich web interface give you full control over the development, deployment, and management lifecycle of your agents.

ElizaOS is deeply integrated with social platforms and blockchains, and its developer community is extremely active—Eliza is already widely used in many blockchain projects. By combining Polkadot with ElizaOS, the ecosystem can spark new AI-driven innovations while reducing the workload for developers, helping Polkadot gain greater recognition in the AI world.

### Why This Plugin Is Critical
The standout value of `eliza-polkadot-assethub` lies in packaging the most frequently used interactions with the Polkadot chain—such as transfers and balance queries—into a single plugin. It also embraces social scenarios by enabling encrypted memo transfers on-chain, making private messaging between accounts possible. This capability is indispensable for social applications and helps integrate Polkadot more seamlessly with Discord, Telegram, and similar platforms. With deep Subscan integration, the plugin can surface increasingly rich data, so users can quickly access trustworthy on-chain information directly within Eliza.

## 2. The Team Behind the Plugin
- **Team Name**: ChainSupport Labs
- **Core Member**: weimeme — nearly three years of Substrate experience, seven years in Ethereum, previously worked on the cross-chain bridge Orbiter, and very familiar with Layer 2 and on-chain security.
- **Long-Term Plan**: Continue delivering foundational tools for the Polkadot ecosystem and submit contributions back to https://github.com/elizaOS/eliza so that more developers can benefit directly.

## 3. Product Positioning and Vision
- Bring Polkadot Asset Hub capabilities to real-world social, gaming, and AI applications via Eliza OS.
- Transform high-frequency needs—encrypted messaging, asset transfers, on-chain data visualization—into standard actions for agents.
- Help new users and teams grasp Polkadot technology and build intelligent assistants that truly “know Polkadot.”

## 4. Feature Overview
### 4.1 Wallet and Asset Management
- Retrieve the current agent’s on-chain address.
- Query balances for DOT and any custom asset ID, targeting a specific address or default account.
- Monitor balance changes to power reminders or automation strategies.

### 4.2 Asset Transfers
- Transfer DOT or arbitrary asset IDs.
- Optionally attach encrypted memos to protect privacy in scenarios like payments or membership renewals.
- Built-in balance checks and address validation help prevent failed transactions.

### 4.3 Encrypted Messaging
- Send end-to-end encrypted messages through zero-amount transfers.
- Built-in support for `sr25519-AES`, `ed25519-AES`, and `ECDSA-AES` algorithms.
- Automatically decrypt received memos, providing a trusted communication channel.

### 4.4 Subscan Data Integration
- Fetch address transfer histories and display memo contents after decryption.
- Locate specific transactions using methods like `getExtrinsicIndexByHash` and `getTransferByHash`.
- Embed real on-chain data in AI agent messages to reinforce trust.

### 4.5 Action API Summary
| Action Name | Purpose | Example Parameters |
|-------------|---------|-------------------|
| `TRANSFER_ASSETS_POLKADOT` | Asset or DOT transfer | `assetId`, `recipient`, `amount`, `memo` |
| `USER_ASSETS_BALANCE` | Query balance for any address | `address`, `assetId` |
| `SEND_MESSAGE` | Send encrypted message | `recipient`, `message` |
| `MY_WALLET_HISTORY` | Retrieve current wallet history | None |
| `GET_MY_WALLET_INFO` | Fetch wallet info | None |

## 5. Getting Started: Step-by-Step
### 5.1 Install the Plugin
```bash
npm install @chainsupport/eliza-polkadot-assethub
```

### 5.2 Configure Environment Variables
```bash
# Required
ASSET_HUB_PRIVATE_KEY=0x...

# Optional
ASSET_HUB_RPC_URL=https://rpc-asset-hub-polkadot.luckyfriday.io
SUBSCAN_X_API_KEY=your-subscan-key
```

### 5.3 Initialize with Eliza Runtime
```typescript
import { polkadotAssetHubPlugin } from '@chainsupport/eliza-polkadot-assethub';

const runtime = await initializeRuntime({
  plugins: [polkadotAssetHubPlugin],
  settings: {
    ASSET_HUB_PRIVATE_KEY: '0x...your-private-key',
    ASSET_HUB_RPC_URL: 'https://rpc-asset-hub-polkadot.luckyfriday.io',
    SUBSCAN_X_API_KEY: 'your-subscan-key',
  },
});
```

### 5.4 Frequently Used Actions
```typescript
// Query the current account's DOT balance
const balanceResult = await runtime.executeAction('USER_ASSETS_BALANCE', {
  address: null,
  assetId: null,
});

// Send a USDT transfer with an encrypted memo
const transferResult = await runtime.executeAction('TRANSFER_ASSETS_POLKADOT', {
  assetId: 1984, // USDT asset ID
  recipient: '14NL8ves2Ue59ZNy73GQT4bhFFNJm3M4eA6yoGvjgAPQMvXe',
  amount: 1000,
  memo: 'Membership recharge',
});

// Deliver an encrypted welcome message
const messageResult = await runtime.executeAction('SEND_MESSAGE', {
  recipient: '16HEJxP62kkaCrM9L3qPfR3xo4Y5hAovT8HfaUek4PiAmZsc',
  message: 'Welcome to the Polkadot AI community',
});
```

## 6. Real-World Use Cases
- **Community Bots**: Broadcast on-chain status updates for community members, execute micro-rewards or airdrops in real time.
- **Game NPCs**: Verify player identities on-chain, distribute rewards or story hints while encrypted memos prevent spoilers.
- **Customer Support Agents**: Quickly verify user payments and respond with encrypted documentation.
- **Investment Assistants**: Track key wallets using Subscan data and issue proactive alerts.

## 7. Security and Privacy
- Private keys are injected via environment variables and never stored or transmitted elsewhere.
- All actions validate inputs with Zod schemas before execution.
- Balance checks, address validation, and comprehensive error handling protect against failed or malicious transactions.
- Built-in logging makes production troubleshooting straightforward.

## 8. Testing and Quality
- **Automated Tests**: `test/subscan-api.test.ts` and `test/substrate-chain.test.ts` cover the core logic.
- **Coverage Reports**: Run `pnpm run coverage` to generate detailed coverage metrics.
- **Manual Test Guide**: `docs/test-guide.md` outlines manual steps to verify `src/actions`, `assethub-service`, and other high-level modules in real scenarios.

## 9. Build and Publishing Support
- Licensed under Apache 2.0.
- Provides `.npmignore`, `tsconfig.json`, `README.md`, and `PUBLISHING.md` for seamless builds and releases.
- `package.json` includes `files`, `keywords`, `repository`, `bugs`, and `homepage`, so it’s ready for npm publication out of the box.

## 10. Project Components and Companion Repositories
- **`eliza-plugin-dot`**: Core implementation offering the primary services and actions for interacting with Polkadot chains. Repository: https://github.com/ChainSupport/eliza-plugin-dot
- **`Eliza-Polkadot-Assethub-AI-Agent`**: A ready-to-run Eliza agent bundled with this plugin; it exercises every feature and demonstrates integration best practices so you can adapt them quickly. Repository: https://github.com/ChainSupport/eliza
- **`eliza-dot-aes`**: Shared AES toolkit that powers memo encryption for the Polkadot ecosystem. Repository: https://github.com/ChainSupport/eliza-dot-aes

## 11. Developer Resources
- Quickstart documentation: https://docs.elizaos.ai/quickstart
- Reference implementation: https://github.com/ChainSupport/eliza

## 12. Future Roadmap (Highlights)
- Deeper integration with DEX platforms to surface staking APR, AMM APR, and more metrics.
- Aggregated swap capabilities, enabling users to review market data and execute trades from a single agent.
- Additional demo bots and templates to help new developers go live quickly.

## 13. Learn More and Contact
- Code repository: https://github.com/ChainSupport/eliza-plugin-dot.git
- Demo agent: https://github.com/ChainSupport/eliza
- Contact email: weimeme067@gmail.com

`@chainsupport/eliza-polkadot-assethub` invites you to build AI agents that fully understand Polkadot Asset Hub, delivering smarter, safer, and more user-centric on-chain experiences.
