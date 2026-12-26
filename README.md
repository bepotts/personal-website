# My personal website

Personal website for myself, built with Next.js and TypeScript.

## About

This is a modern, static personal website featuring a clean layout with header, main content, and footer sections. The site is optimized for static export and includes Google Analytics integration.

## Tech Stack

- **Framework**: Next.js 16.0.10
- **Language**: TypeScript
- **UI Library**: React 19.2.1
- **Styling**: Tailwind CSS v4
- **Fonts**: Geist Sans & Geist Mono (Google Fonts)
- **Testing**: Jest with React Testing Library
- **Code Quality**: ESLint, Prettier

## Features

- Static site generation (SSG) with Next.js export
- Responsive design with Tailwind CSS
- Component-based architecture
- Comprehensive test coverage
- Google Analytics integration
- Modern font loading with Next.js font optimization

## Installation

### Prerequisites

- Node.js 22 (used in CI)
- npm or yarn

### Setup

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd personal_website
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Run the development server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to see the site.

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the production static site
- `npm run start` - Start the production server (after build)
- `npm run lint` - Run ESLint to check for code issues
- `npm run format` - Format code with Prettier
- `npm run format:check` - Check code formatting without making changes
- `npm test` - Run tests once
- `npm run test:watch` - Run tests in watch mode
- `npm run test:coverage` - Run tests with coverage report

## Project Structure

```
personal_website/
├── app/                    # Next.js app directory
│   ├── layout.tsx         # Root layout with metadata and fonts
│   ├── page.tsx           # Home page
│   └── globals.css        # Global styles
├── components/            # React components
│   └── layout/           # Layout components
│       ├── header/       # Header component
│       ├── main/         # Main content component
│       └── footer/       # Footer component
├── public/               # Static assets
│   ├── icons/           # SVG icons
│   └── *.svg            # Other SVG assets
```

## Building for Production

To build the static site for production:

```bash
npm run build
```

The static files will be generated in the `out/` directory, ready to be deployed to any static hosting service.

## CI/CD

Three GitHub Actions workflows install dependencies with `npm ci` using Node.js 22:

- [Test](.github/workflows/test.yml) checks lint and formatting, runs Jest, and
  uploads coverage reports.
- [Build](.github/workflows/build.yml) builds the static site, checks TypeScript,
  and uploads the `out/` directory.
- [Release](.github/workflows/release.yml) runs both Test and Build for tags
  matching `v*`. After both succeed, it packages the tested build as
  `static-site.tar.gz` and publishes a GitHub release with generated release notes.

Test and Build run on pushes and pull requests to `main` and `master`, and can
also be run manually from the Actions tab. New runs cancel older runs for the
same branch or pull request. Build and coverage artifacts are retained for 14 days
and can be downloaded from the workflow run summary.

To publish a release, push a version tag pointing to the commit you want to release:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The release archive contains the static site's files at its root, ready to extract
and upload to a static hosting service. Hosting deployment is not configured.
The workflows use the built-in GitHub token; no additional secrets are required.

### Running workflows locally

Install [act](https://nektosact.com/installation/index.html) and start a
Docker-compatible container engine. On macOS, install act with `brew install act`.
Then run these commands from the repository root:

```bash
npm run act:list     # List available jobs
npm run act:test     # Lint, formatting, and tests on Node.js 22, 24, and 26
npm run act:build    # Build and type-check on Node.js 22, 24, and 26
npm run act:ci       # Run both Test and Build
npm run act:release  # Run release checks and package the site locally
npm run act:all      # List jobs, run CI, then run the local release
```

The repository's `.actrc` selects an Ubuntu runner image, uses `linux/amd64`
(including on Apple Silicon), and runs one top-level job at a time. Build and Test each run their Node.js
matrix sequentially. Failed runs automatically remove their containers and
volumes.
The first run downloads the runner image, actions, and Node.js dependencies.
Artifacts are stored under the ignored `.artifacts/` directory using act's local
artifact server.

To run a single Node.js version or preview execution without running containers:

```bash
npm run act:test -- --matrix node-version:26
npm run act:build -- --matrix node-version:26
npm run act:release -- --dryrun
```

The local release command simulates a `v0.0.0-local` tag event without creating a
tag. It runs all test and build versions, packages the Node.js 26 build, and saves
the archive as a `local-release` artifact. GitHub release publication is skipped
under act, so the command does not publish a release or require a GitHub token.

## Development

The project uses:

- **TypeScript** for type safety
- **Tailwind CSS** for styling
- **Jest** for unit testing
- **ESLint** for code linting
- **Prettier** for code formatting

Make sure to run tests and linting before committing:

```bash
npm run test
npm run lint
npm run format:check
```
