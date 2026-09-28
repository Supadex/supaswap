***REMOVED*** SupaDex Core Trading Frontend Architecture (`/frontend`)

***REMOVED******REMOVED*** 1. Executive Summary
The **SupaDex Core Frontend** is the primary trading and liquidity provision interface for the SupaDex AMM protocol. It communicates directly with the singleton `SupaPoolManager`, `SupaVault`, `SupaRouter`, `SupaPositionManager`, and `SupaQuoter` smart contracts.

---

***REMOVED******REMOVED*** 2. Multi-Curve Architecture: Swapper UX vs. LP Provision

SupaDex decouples AMM curve mathematics into three dedicated engines (`CLAMMEngine`, `BinAMMEngine`, `StableAMMEngine`), uniquely identified by `PoolKey.curveType`.

***REMOVED******REMOVED******REMOVED*** A. Frictionless Automated Swap Routing (`/swap`)
* **Uniswap-Grade Experience**: Swappers never manually select pools or curve types.
* **Automated Multi-Quote Resolution**: When the user enters Token In, Token Out, and Amount, the frontend/quoter concurrently simulates quotes across all existing pools for that pair across `CLAMM`, `BinAMM`, and `StableAMM`.
* **Winning Route Dispatch**: The route producing the highest output and lowest price impact is automatically selected and passed to `SupaRouter.swap()`.

***REMOVED******REMOVED******REMOVED*** B. Explicit LP Strategy Configuration (`/pools`)
* **Liquidity Provider Choices**: When creating a pool or adding liquidity, LPs explicitly select:
  1. **Concentrated Liquidity (CLAMM)**: For volatile pairs with custom range orders $[P_{min}, P_{max}]$.
  2. **Discretized Bins (BinAMM)**: For zero-slippage active bin liquidity distribution.
  3. **Stableswap (StableAMM)**: For pegged/correlated assets utilizing the amplified invariant.
  4. **Fee Tier & Plugin Configuration**: Selecting base fee (e.g., 0.05%, 0.30%) and native LVR / Anti-JIT hook attachments.

---

***REMOVED******REMOVED*** 3. Directory Structure & Layer Separation

```
frontend/src/
├── assets/                  ***REMOVED*** Optimized SVGs, brand marks, and tokens
├── components/
│   ├── ui/                  ***REMOVED*** Atomic Reusable Component Library
│   │   ├── Button/          ***REMOVED*** Multi-variant Apple-style interactive buttons
│   │   ├── Card/            ***REMOVED*** Glass, elevated, and surface card containers
│   │   ├── Input/           ***REMOVED*** TextInput, NumberInput, TokenAmountInput with balance hooks
│   │   ├── Select/          ***REMOVED*** Headless accessible select with animated options
│   │   ├── Modal/           ***REMOVED*** Dialog and mobile slide-up sheet drawers
│   │   ├── Toast/           ***REMOVED*** Dynamic Island floating notification stack
│   │   ├── Alert/           ***REMOVED*** Informational, warning, error, and LVR fee notices
│   │   ├── Table/           ***REMOVED*** High-performance virtualized pool & position tables
│   │   ├── Tabs/            ***REMOVED*** Segmented pill control with fluid sliding indicator
│   │   ├── Badge/           ***REMOVED*** Status indicators (Curve type, Anti-JIT status, MEV protected)
│   │   ├── Skeleton/        ***REMOVED*** Shimmer geometry matching exact loading states
│   │   ├── Loader/          ***REMOVED*** Apple spinner and progress indicator
│   │   ├── Dropdown/        ***REMOVED*** Action menus and context triggers
│   │   ├── Popover/         ***REMOVED*** Tooltips and slippage parameter controls
│   │   ├── Slider/          ***REMOVED*** High-precision tick range and percentage sliders
│   │   └── Toggle/          ***REMOVED*** iOS-style smooth state switchers
│   ├── web3/                ***REMOVED*** Web3-specific reusable UI blocks
│   │   ├── ConnectWallet/   ***REMOVED*** Reown AppKit customized wallet trigger
│   │   ├── NetworkBadge/    ***REMOVED*** Active chain selector with latency & block height
│   │   ├── TokenSelector/   ***REMOVED*** Token search modal with ERC-20 & ERC-6909 tabs
│   │   ├── TxProgressModal/ ***REMOVED*** Unlock callback & multi-hop transaction tracker
│   │   └── SlippageModal/   ***REMOVED*** Slippage tolerance, deadline & MEV protection settings
│   └── layout/              ***REMOVED*** App Shell (Navbar, Footer, Subnav, MobileDrawer)
├── config/                  ***REMOVED*** App configuration, Reown Project ID, chain configs, RPCs
├── constants/               ***REMOVED*** Contract ABIs, deployed addresses, token lists, error codes
├── context/                 ***REMOVED*** ThemeContext, NotificationContext, DexContext
├── hooks/
│   ├── useTheme.ts          ***REMOVED*** Dark / Light theme controller
│   ├── useDebounce.ts       ***REMOVED*** Input debounce for quoter simulations
│   ├── useSupaVault.ts      ***REMOVED*** ERC-6909 claims balance, deposit & settlement hooks
│   ├── usePoolManager.ts    ***REMOVED*** Pool state, slot0, tick bitmap & dynamic fee query
│   ├── useSupaRouter.ts     ***REMOVED*** Multi-hop swap execution via Permit2 & flash accounting
│   ├── useSupaQuoter.ts     ***REMOVED*** Static zero-gas off-chain swap quote simulator
│   └── usePositions.ts      ***REMOVED*** ERC-721 Concentrated & Bin liquidity position management
├── pages/                   ***REMOVED*** Route Pages (Lazy-loaded)
│   ├── Swap/                ***REMOVED*** Multi-curve swap interface with dynamic LVR chart
│   ├── Liquidity/           ***REMOVED*** Pool overview, TVL ranking & curve selector
│   ├── AddLiquidity/        ***REMOVED*** Concentrated CLAMM range picker & Bin AMM distributor
│   ├── Positions/           ***REMOVED*** User LP positions, unclaimed fees & compounding
│   ├── Claims/              ***REMOVED*** ERC-6909 internal vault claims management
│   └── NotFound/            ***REMOVED*** 404 Fallback page
├── providers/               ***REMOVED*** AppProviders (Reown AppKit, Wagmi, TanStack Query, Theme)
├── routes/                  ***REMOVED*** React Router configuration with Suspense boundaries
├── types/                   ***REMOVED*** Strict TypeScript definitions matching web3 contracts
└── utils/                   ***REMOVED*** Pure utility functions (cn, formatters, bigInt math, error handling)
```

---

***REMOVED******REMOVED*** 4. Web3 State & Dual-Ledger Flow

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                   USER ACTION (SWAP / LP)                              │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              REOWN APPKIT + WAGMI PROVIDER                             │
│  • Account Address, Chain ID, Connector State, EIP-1193 Provider                        │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                  DEX TRANSACTION PIPELINE                              │
│                                                                                        │
│   ┌────────────────────────────────────────────────────────────────────────────────┐   │
│   │ 1. Balance Discovery: ERC-20 Physical Tokens + ERC-6909 Internal Vault Claims  │   │
│   │ 2. Route & Quote: Off-chain simulation via `SupaQuoter` with dynamic LVR decay │   │
│   │ 3. Settlement: Single-signature Permit2 approval + `SupaRouter.unlock()`       │   │
│   │ 4. Delta Resolution: Instant settlement or ERC-6909 claim balance crediting   │   │
│   └────────────────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

***REMOVED******REMOVED*** 5. Design Token Matrix (Light / Dark Monochromatic)

* **Base Canvas**: Dark `***REMOVED***08090B` / Light `***REMOVED***F8F9FA`
* **Card Surface**: Dark `***REMOVED***111317` / Light `***REMOVED***FFFFFF`
* **Elevated Surface**: Dark `***REMOVED***181A20` / Light `***REMOVED***F1F3F5`
* **Hairline Border**: Dark `rgba(255, 255, 255, 0.08)` / Light `rgba(0, 0, 0, 0.09)`
* **Active Border**: Dark `rgba(255, 255, 255, 0.22)` / Light `rgba(0, 0, 0, 0.25)`
* **Brand Accent**: Dark `***REMOVED***22C55E` / Light `***REMOVED***16A34A`
* **Brand Purple (Claims)**: Dark `***REMOVED***A855F7` / Light `***REMOVED***7E22CE`
* **Typography**: Primary `***REMOVED***F3F4F6` (Dark) / `***REMOVED***0F172A` (Light); Secondary `***REMOVED***9CA3AF` / `***REMOVED***475569`.
