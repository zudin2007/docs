# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the official ENS documentation site ([docs.ens.domains](https://docs.ens.domains)), built with [Vocs](https://vocs.dev/) and deployed to Cloudflare Pages. The site provides comprehensive documentation for ENS (Ethereum Name Service) protocol, smart contracts, governance, and integrations.

**Key attributes:**
- Documentation framework: [Vocs](https://vocs.dev/) (Docs framework built on React + Vite)
- Language: TypeScript + React + MDX
- Styling: Tailwind CSS 4.0
- Package manager: Bun 1.2.8+
- Node version: 22+
- Deployment: Cloudflare Pages with Omnipin for IPFS pinning
- Repository: [ensdomains/docs](https://github.com/ensdomains/docs)

## Development Commands

```bash
# Install dependencies
bun install

# Start development server (generates external content first, then serves)
bun run dev

# Build for production (runs generation + build)
bun run build

# Preview production build locally
bun run preview

# Regenerate external content only (ENSIPs, deployments, DAO proposals)
bun run generate

# Format code with Prettier
bunx prettier --write .

# Deploy to Cloudflare Pages (manual, for testing)
bun run deploy
```

**Key requirement:** Bun 1.2.8+, Node 22+

## Architecture

### Directory Structure

```
src/
├── pages/              # MDX documentation content organized by topic
│   ├── contracts/      # Smart contract documentation
│   ├── dao/           # DAO/governance documentation
│   ├── ensip/         # ENSIP proposals (auto-generated)
│   ├── resolvers/     # Resolver documentation
│   ├── web/           # Web integration guides
│   ├── wrapper/       # NameWrapper documentation
│   ├── dweb/          # Decentralized web documentation
│   ├── dns/           # DNS documentation
│   ├── resolution/    # Resolution process docs
│   ├── learn/         # Learning materials
│   ├── registry/      # Registry documentation
│   └── dao/proposals/ # DAO proposal files (user-created, numbered like 1.2.mdx)
├── components/        # React components for use in MDX pages
├── hooks/            # Custom React hooks (useEnsTexts, useEnsAddresses)
├── lib/              # Utility functions and remark plugins
├── data/             # Static data files
│   └── generated/    # Generated data from build scripts (git-ignored)
├── public/           # Static assets
├── styles.css        # Tailwind CSS configuration
├── layout.tsx        # Root layout component
└── footer.tsx        # Footer component

scripts/
├── run-plugins.ts    # Entry point that runs all content generation
├── ensips.ts         # Fetches ENSIPs from ensdomains/ensips repo
├── deployments.ts    # Fetches contract addresses from ens-contracts repo
└── dao-proposals.ts  # Generates sidebar for local DAO proposal files

functions/
└── api/             # Cloudflare Pages Functions
    ├── og/          # OpenGraph image generation
    └── blah/        # Analytics proxy

vocs.config.tsx      # Vocs configuration with sidebar structure and theming
```

### Content Generation (`scripts/`)

External content is fetched at build time via `bun run generate`. The generation process:

1. **ensips.ts**: 
   - Fetches ENSIP markdown files from [ensdomains/ensips](https://github.com/ensdomains/ensips) master branch
   - Converts them to MDX format
   - Generates `src/data/generated/ensips-sidebar.json` for navigation
   - Outputs converted files to `src/pages/ensip/`
   - Caches locally in `src/data/generated/` (delete to re-fetch)

2. **deployments.ts**:
   - Fetches contract address data from [ensdomains/ens-contracts](https://github.com/ensdomains/ens-contracts) staging branch
   - Processes multiple network configurations
   - Generates `src/data/generated/deployments.json` used by `ContractDeployments.tsx`
   - Caches locally (delete to re-fetch)

3. **dao-proposals.ts**:
   - Scans `src/pages/dao/proposals/` for proposal files
   - Files should be named like `1.2.mdx` (Term 1, Proposal 2)
   - Generates `src/data/generated/dao-proposals-sidebar.json`

All generated files are cached locally—delete `src/data/generated/` to force re-fetching from external sources.

### React Components

Key components in `src/components/`:
- **ContractDeployments.tsx**: Displays contract addresses across networks (uses deployments.json)
- **Libraries.tsx**: Lists integration libraries
- **EnsipHeader.tsx**: Displays ENSIP metadata (number, status, author)
- **ConnectKits.tsx**: Shows wallet connection options
- **QandA.tsx**: Interactive Q&A component
- **DNSGrid.tsx**: DNS integration examples
- **SendTransaction.tsx**: Web3 transaction display component
- **Avatar.tsx**, **EnsProfile.tsx**: ENS-specific UI components
- **ui/**: Basic UI components (Button, Card, Badge, Table, Input, Typography)

### Configuration

- **`vocs.config.tsx`**: Main Vocs configuration
  - Sidebar structure with collapsible sections
  - Edit links pointing to GitHub
  - Custom theme using ENS brand colors (CSS variables)
  - Mermaid diagram support via `@theguild/remark-mermaid`
  - Plausible Analytics integration (proxied via `/api/blah/`)
  - OpenGraph image generation via Cloudflare Pages Functions
  - Banner for deployment previews (e.g., ENSv2 docs)

- **`vocs.config.tsx` environment handling**:
  - Uses `CF_PAGES_BRANCH` to detect production (branch === 'master')
  - Production URL: https://docs.ens.domains
  - Preview URL: `${CF_PAGES_URL}` for PR previews

- **`functions/api/`**: Cloudflare Pages Functions
  - `/api/og`: OpenGraph image generation
  - `/api/blah/`: Analytics proxy for Plausible

### Styling and Theme

- **`styles.css`**: Tailwind CSS v4.0 with ENS custom CSS variables
- **Theme colors**: Defined as CSS variables (--ens-background, --ens-text, --ens-blue-primary, etc.)
- **No semicolons**: Matches Prettier configuration
- **Responsive design**: Mobile-first approach with Tailwind

## Development Workflow

### Starting Development

1. Install dependencies: `bun install`
2. Start dev server: `bun run dev`
3. The dev server runs generation first, then serves on http://localhost:5173 (typical Vocs port)
4. Browser auto-refreshes on file changes

### Adding Documentation

1. Create `.mdx` file in appropriate `src/pages/` subdirectory
2. Use MDX syntax (React components + Markdown)
3. Import and use components from `src/components/`
4. Add sidebar entry to `vocs.config.tsx` if it's a new section

### Modifying Sidebar

Edit the `sidebar` array in `vocs.config.tsx`. Structure:
```tsx
{
  text: 'Section Name',
  collapsed: true,  // Optional: collapsible section
  items: [
    {
      text: 'Page Name',
      link: '/path/to/page',
      items: [/* nested items */]
    }
  ]
}
```

Auto-generated sections:
- ENSIP proposals: populated from `src/data/generated/ensips-sidebar.json`
- DAO proposals: populated from `src/data/generated/dao-proposals-sidebar.json`

### Working with External Content

If external sources change, regenerate:
```bash
# Delete cache to force re-fetch
rm -rf src/data/generated/
# Regenerate
bun run generate
```

**Common changes:**
- ENSIPs updated in [ensdomains/ensips](https://github.com/ensdomains/ensips): regenerate ensips
- Contract deployments updated in [ensdomains/ens-contracts](https://github.com/ensdomains/ens-contracts) staging: regenerate deployments
- DAO proposals added to `src/pages/dao/proposals/`: regenerate dao-proposals

### DAO Proposal Files

Format: `src/pages/dao/proposals/<term>.<proposal>.mdx`
Example: `src/pages/dao/proposals/1.2.mdx` for Term 1, Proposal 2

These are manually created user files, not auto-generated. Create them as standard MDX pages.

## Code Style & Conventions

### Prettier Configuration

- **No semicolons** at end of statements
- **Single quotes** for strings
- **2-space indentation**
- **Import sorting**: third-party → @/ imports → relative imports

Format before committing: `bunx prettier --write .`

### TypeScript

- Use TypeScript for all `.ts` and `.tsx` files
- Target: ES2020+ (determined by Vocs/Vite defaults)
- No strict null checks needed beyond standard TS defaults

### React & MDX

- Functional components only
- Use hooks for state management
- MDX files can import and use React components
- Keep components focused and reusable

### Naming

- Components: PascalCase (e.g., `ContractDeployments.tsx`)
- Utility functions: camelCase
- Constants: UPPER_SNAKE_CASE for true constants
- Files/folders: kebab-case for utility functions, PascalCase for components

### Comments

- Keep comments minimal—well-named identifiers should be self-documenting
- Add comments only when the WHY is non-obvious (hidden constraint, workaround, etc.)
- No multiline docstrings or comment blocks

## Testing & Validation

### Pre-commit Checks

No automated tests in repository, but validate:

1. **Format check**: `bunx prettier --check .` (catches formatting issues)
2. **Build check**: `bun run build` (ensures build succeeds)
3. **Type check**: TypeScript compiler (implicit during build)

### Manual Testing

1. Start dev server: `bun run dev`
2. Navigate pages to verify:
   - Layout renders correctly
   - Links work
   - Components display properly
   - External content (ENSIPs, deployments) appears
3. Test on mobile via dev tools
4. Preview production build: `bun run preview`

### Deployment Preview

Each push to a branch (non-master) triggers Cloudflare Pages build:
- Preview URL shown in GitHub PR
- Full build validation occurs before preview is available
- Check build logs if preview fails

## Deployment

### Automatic Deployment

- **Master branch**: Auto-deployed to https://docs.ens.domains on push
- Build process: `bun run build` (includes generation)
- Deployment platform: Cloudflare Pages

### Scheduled Omnipin Deployment

GitHub Actions workflow (`.github/workflows/omnipin.yml`):
- Runs monthly on 1st at 9:30 AM UTC (can trigger manually)
- Pins site to IPFS via Omnipin
- Uses Filecoin for storage and pinning
- Requires secrets: `OMNIPIN_FILECOIN_TOKEN`, `OMNIPIN_PK`
- Requires variables: `OMNIPIN_ENS`, `OMNIPIN_SAFE`
- Requires Node 22, Bun 1.2.8

### Manual Deployment

```bash
bun run deploy  # Runs build then deploys via Wrangler
```

## Common Tasks for AI Assistants

### Adding a New Documentation Page

1. Determine category (e.g., `contracts/`, `web/`, `resolvers/`)
2. Create `src/pages/<category>/<page-name>.mdx`
3. Use existing pages as templates for structure
4. Import components as needed: `import { ComponentName } from '@/components'`
5. Add sidebar entry to `vocs.config.tsx`
6. Test: `bun run dev` then navigate to new page

### Updating Sidebar Structure

1. Edit `vocs.config.tsx` sidebar array
2. Reorganize sections or add nested items
3. Test: `bun run dev` and verify navigation
4. Remember: don't edit auto-generated sections (ENSIPs, DAO proposals)

### Fixing Broken Links

1. Search: `grep -r "link: '/path/to" vocs.config.tsx src/pages/`
2. Verify target page exists at `src/pages/path/to/page.mdx`
3. Update link in source file if page was moved/renamed
4. Check edit links point to correct GitHub paths

### Using a Component in MDX

```mdx
---
# Frontmatter (optional)
---

import { ComponentName } from '@/components'

# Page Title

<ComponentName prop="value" />

Rest of markdown content...
```

### Regenerating External Content

```bash
# One specific type
rm -rf src/data/generated/ensips-sidebar.json  # Then run generate
# All
rm -rf src/data/generated/
bun run generate
```

### Updating Web3 Dependencies

Main dependencies:
- `wagmi`: React hooks for Ethereum
- `viem`: Ethereum utilities library
- `react-query`: Data fetching and caching

Update all: `bun update`
Update specific: `bun add -D package@version`

## Troubleshooting

### Build Fails During Generation

**Symptom**: Build fails in `bun run build` or `bun run generate`

**Solutions**:
1. Check external repos are accessible (GitHub API limits?)
2. Delete cache: `rm -rf src/data/generated/`
3. Verify Bun version: `bun --version` (need 1.2.8+)
4. Check Node version: `node --version` (need 22+)
5. Reinstall: `rm -rf node_modules bun.lockb && bun install`

### Dev Server Won't Start

**Symptom**: `bun run dev` fails or hangs

**Solutions**:
1. Clear cache: `rm -rf node_modules .vocs-cache && bun install`
2. Check port 5173 is available
3. Ensure generation completes: `bun run generate` separately first
4. Kill any existing process: `lsof -i :5173` then kill PID

### Links Return 404

**Symptom**: Navigation links work in dev but return 404 in production

**Common causes**:
- Sidebar link doesn't match actual file path
- Page was moved but link wasn't updated
- Auto-generated content wasn't regenerated before deploy

**Solutions**:
1. Verify file exists: `ls src/pages/path/to/file.mdx`
2. Check link in `vocs.config.tsx` matches file path (without .mdx)
3. Regenerate if using auto-generated content: `rm -rf src/data/generated/ && bun run generate`

### Components Don't Render in MDX

**Symptom**: Component shows as text or errors

**Solutions**:
1. Check import path: `import { ComponentName } from '@/components'`
2. Verify component exports default: `export default ComponentName`
3. Check props are passed correctly (TypeScript will catch type errors)
4. Ensure component is in `src/components/` directory

### TypeScript Errors

**Symptom**: Build fails with TS errors

**Solutions**:
1. Check file has `.ts` or `.tsx` extension (not `.js`)
2. Verify imports use correct paths
3. Ensure component props match expected types
4. Run `tsc --noEmit` to get full type report

### Cloudflare Pages Deploy Fails

**Symptom**: Build succeeds locally but fails on Cloudflare

**Common causes**:
- Bun version mismatch (Cloudflare uses different version)
- Missing environment variables
- Network access to external APIs blocked

**Solutions**:
1. Check workflow logs in GitHub Actions
2. Verify `package.json` engines match Cloudflare defaults
3. Test build with: `bun run build`
4. Check environment variables in Cloudflare Pages settings

## Edit Link Configuration

Edit links automatically point to GitHub source:
- Regular pages: `github.com/ensdomains/docs/edit/master/src/pages/<path>`
- ENSIP pages: `github.com/ensdomains/ensips/edit/master/ensips/<number>.md`

This is configured in `vocs.config.tsx` editLink pattern. Users can edit directly from docs.ens.domains.

## Analytics

Plausible Analytics integration:
- Endpoint: `/api/blah/event` (proxied via Cloudflare)
- Script: `/api/blah/script` (also proxied)
- Domain tracking: `docs.ens`
- Prevents ad blockers from blocking analytics

## Theme and Branding

ENS brand colors via CSS variables:
- `--ens-background`: Page background
- `--ens-text`: Primary text color
- `--ens-blue-primary`: Primary accent (light mode)
- `--ens-blue-bright`: Accent (dark mode)

Customizable in `src/styles.css`. Vocs theme respects light/dark mode system preference.

## Dependencies Overview

**Key packages:**
- `vocs@^1.4.1`: Documentation framework
- `react@19.2.1`: UI framework
- `wagmi@2.19.5`: Ethereum React hooks
- `viem@2.41.2`: Ethereum utilities
- `tailwindcss@4.0.7`: Styling framework
- `@tanstack/react-query@5.64.1`: Data fetching
- `@theguild/remark-mermaid@0.2.0`: Mermaid diagram support

See `package.json` for complete list and versions.
