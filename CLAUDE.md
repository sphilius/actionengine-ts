# Action Engine TypeScript - Development Guide

**Last Updated:** November 16, 2025

## Project Overview

**Action Engine TypeScript** is a foundational library for building agentic streaming systems by Google DeepMind. It provides well-defined abstractions for:
- **Streaming data processing** with lazy tree-like chunk streams
- **Action execution** with typed inputs/outputs
- **Session management** for execution contexts with middleware support
- **Content representation** including MIME types, audio/video, and prompts
- **Integration foundations** for external APIs (Google Generative AI, Google Drive, etc.)

**Current Version:** 0.0.5 (Alpha)
**Status:** ⚠️ Under Heavy Development - Expect bugs and breaking changes
**License:** Apache-2.0
**Maintainer:** Google DeepMind

---

## Repository Structure

```
actionengine-ts/
├── index.ts                          # Main export file
├── interfaces.ts                     # Core type definitions (5.5 KB)
├── package.json                      # Project metadata & dependencies
├── tsconfig.json                     # TypeScript strict mode configuration
├──
├── /stream                           # Core streaming infrastructure
│   ├── interfaces.ts                 # Stream, ReadableStream, WritableStream
│   ├── index.ts                      # Stream class implementation
│   └── stream.ts                     # Tree-like lazy stream processing
│
├── /content                          # Content & data utilities (5 files)
│   ├── content.ts                    # Content builders & helpers
│   ├── content_test.ts               # Content tests
│   ├── mime.ts                       # MIME type parsing & utilities
│   ├── mime_test.ts                  # MIME tests
│   ├── audio.ts                      # Audio chunk handling
│   ├── audio_test.ts                 # Audio tests
│   ├── video.ts                      # Video chunk handling
│   ├── prompt.ts                     # Prompt creation utilities
│   ├── prompt_test.ts                # Prompt tests
│   └── index.ts                      # Content module exports
│
├── /sessions                         # Session management (4 files)
│   ├── session.ts                    # Core Session interface implementation
│   ├── local.ts                      # LocalSession in-memory implementation
│   ├── middleware/                   # Middleware support
│   │   ├── debug.ts                  # Debug middleware for logging
│   │   └── index.ts                  # Middleware exports
│   ├── utils.ts                      # Session utilities
│   └── index.ts                      # Sessions module exports
│
├── /actions                          # Pre-built action implementations
│   ├── common.ts                     # Common action utilities
│   ├── toy.ts                        # Simple toy actions for testing
│   ├── /google                       # Google API integrations
│   │   ├── genai.ts                  # Google Generative AI action
│   │   └── index.ts                  # Google actions exports
│   ├── /drive                        # Google Drive integration
│   │   ├── drive.ts                  # Drive operations
│   │   └── index.ts                  # Drive exports
│   ├── /evergreen                    # Network & streaming actions
│   │   ├── net.ts                    # Network abstractions
│   │   ├── net_test.ts               # Network tests
│   │   ├── run.ts                    # Evergreen run actions
│   │   ├── run_test.ts               # Run tests
│   │   └── index.ts                  # Evergreen exports
│   └── index.ts                      # Actions module exports
│
├── /async                            # Async utilities (2 files)
│   ├── index.ts                      # Async merge & racing
│   └── async.ts                      # Async implementation
│
├── /base64                           # Base64 encoding/decoding (2 files)
│   ├── index.ts                      # Base64 exports
│   └── base64.ts                     # Base64 implementation
│
├── /testing                          # Testing utilities (2 files)
│   ├── index.ts                      # Testing exports
│   └── test_utils.ts                 # Jasmine matchers & helpers
│
├── /examples                         # Usage examples
│   ├── /google
│   │   ├── /basic                    # Basic GenAI API usage
│   │   ├── /live                     # Real-time audio/video interaction
│   │   └── index.html                # Example web interface
│   ├── /drive                        # Google Drive integration example
│   ├── /custom_action                # Custom action implementation guide
│   └── index.html                    # Main examples page
│
├── /dist                             # Compiled output (generated)
│   ├── actionengine.js               # ESM bundle for browsers
│   ├── actionengine.node.js          # Node.js version with polyfills
│   ├── actionengine.d.ts             # TypeScript type definitions
│   └── *.js.map                      # Source maps
│
└── /docs                             # Documentation
    └── [this file: CLAUDE.md]
```

---

## Core Architecture

### 1. **Chunk System** (Smallest unit of streaming data)

```typescript
// Two types of chunks:
interface DataChunk {
  data: Uint8Array;           // Binary content
  metadata?: ChunkMetadata;   // MIME type, role, capture time
}

interface RefChunk {
  ref: string;                // Reference to content elsewhere
  metadata?: ChunkMetadata;
}

// Unified type
type Chunk = DataChunk | RefChunk;
```

**Metadata Structure:**
```typescript
interface ChunkMetadata {
  mimetype?: Mimetype;        // Structured MIME type
  role?: string;              // e.g., 'user', 'assistant', 'system'
  captureTime?: Date;         // When chunk was created
  experimental?: Any[];       // Custom metadata
}
```

### 2. **Stream Interfaces**

```typescript
// Readable: async iterable that can also be awaited
type ReadableStream<T> = AsyncIterable<T> & PromiseLike<T[]>;

// Writable: push-based interface
interface WritableStream<T> {
  write(value: StreamItems<T>): Promise<void>;
  writeAndClose(value: StreamItems<T>): Promise<void>;
  close(): Promise<void>;
  error(reason?: string): void;
}

// Bidirectional
interface Pipe<T> extends ReadableStream<T>, WritableStream<T> {}

// Concrete implementation: lazy tree-like streams
class Stream<T> implements ReadableStream<T>, WritableStream<T> {
  async *[Symbol.asyncIterator](): AsyncIterator<T>;
  write(value: StreamItems<T>): Promise<void>;
  writeAndClose(value: StreamItems<T>): Promise<void>;
  close(): Promise<void>;
  error(reason?: string): void;
  readonly isClosed: boolean;
  readonly size: number;
  readonly items: StreamItems<T>[];
}
```

### 3. **Action System** (Core abstraction for operations)

```typescript
// Generic action base class
abstract class Action<
  T extends Dict<Input> = Dict<Input>,    // Typed inputs
  U extends Dict<Output> = Dict<Output>   // Typed outputs
> {
  abstract run(session: Session, inputs: T, outputs: U): Promise<void>;
}

// Type extraction utilities
type ActionInputs<T> = T extends Action<infer U> ? U : never;
type ActionOutputs<T> = T extends Action<never, infer V> ? V : never;
```

**Example Action:**
```typescript
// Generates content using GenAI API
class GenerateContent extends Action<
  { prompt: Input<DataChunk> },
  { result: Output<DataChunk> }
> {
  async run(session, inputs, outputs) {
    // Stream prompt chunks → call GenAI API → write result chunks
  }
}
```

### 4. **Session System** (Execution context)

```typescript
interface Session {
  // Create a new pipe for communication
  pipe<T extends Chunk = Chunk>(): Pipe<T>;

  // Execute an action with inputs/outputs
  run<T extends Action>(
    action: T,
    inputs: ActionInputs<T>,
    outputs: ActionOutputs<T>
  ): Promise<void>;
}

// Implementation: in-memory session
class LocalSession implements Session {
  pipe<T extends Chunk>(): Pipe<T>;
  run<T extends Action>(...): Promise<void>;
}

// Middleware pattern for customization
type Middleware = (session: Session) => Session;
```

### 5. **Processor System** (Stream transformations)

```typescript
// Transform a unified chunk stream with labeled channels
type Processor<
  I extends string = string,  // Input channel names
  O extends string = string,  // Output channel names
  T extends Chunk = Chunk,    // Input chunk type
  U extends Chunk = Chunk     // Output chunk type
> = (stream: AsyncIterable<[I, T]>) => AsyncGenerator<[O, U]>;
```

---

## Current State & Known Issues

### ✅ What's Working

1. **Core Architecture**
   - Stream abstraction and lazy evaluation model
   - Action and processor type system
   - Session context management
   - Chunk metadata system

2. **Build System**
   - TypeScript compilation (tsc)
   - ESM bundling (esbuild)
   - Source map generation
   - Type definition bundling (Rollup)

3. **Integration Foundations**
   - Google Generative AI action scaffolding
   - Google Drive integration foundation
   - Evergreen network abstractions

4. **Development Experience**
   - Hot reload with Nodemon
   - Concurrent build tasks
   - ESLint with TypeScript support

### ⚠️ Known Issues & Blockers

#### 1. **TypeScript Compilation Errors (CRITICAL)**
- **Issue:** Tests fail to compile due to Jasmine type definitions not being recognized
- **Error:** `TS2582: Cannot find name 'describe'`, `Cannot find name 'it'`, etc.
- **Files Affected:**
  - `actions/evergreen/net_test.ts` (20+ errors)
  - `actions/evergreen/run_test.ts` (20+ errors)
  - `content/*_test.ts` (30+ errors)
  - `testing/test_utils.ts` (Jasmine namespace issues)
- **Root Cause:** `@types/jasmine` is in `devDependencies` but tsconfig.json excludes `**/*.js` files, preventing type resolution
- **Fix Needed:** Update tsconfig.json to properly include test files or adjust typeRoots

#### 2. **Missing Runtime Dependencies**
- **Issue:** `@google/genai` module cannot be found at runtime
- **Error:** `TS2307: Cannot find module '@google/genai'`
- **Affected File:** `actions/google/genai.ts:9`
- **Status:** Package is in dependencies but not installed
- **Fix:** Run `npm install` to fetch all dependencies

#### 3. **TypeScript Type Strictness Incompatibilities**
- **Issue:** SharedArrayBuffer compatibility with BlobPart in ES2024 target
- **Error:** `TS2322: Type 'Uint8Array<ArrayBufferLike>' is not assignable to type 'BlobPart'`
- **Files Affected:**
  - `content/content.ts:159`
  - `content/video.ts:24`
- **Root Cause:** Strict array typing in TypeScript 5.7 vs older DOM lib definitions
- **Fix Needed:** Either:
  - Update DOM lib types in tsconfig.json
  - Use type assertions in affected code
  - Update to newer TypeScript version with compatible DOM types

#### 4. **Missing Optional Dependencies**
- **Issue:** Example demos cannot compile without optional dev dependencies
- **Error:** `TS2307: Cannot find module 'lit'`
- **Files Affected:**
  - `examples/google/live/index.ts` - Missing `lit` and `lit/decorators.js`
- **Status:** `lit` is in devDependencies but not installed
- **Fix:** Run `npm install`

#### 5. **Example Code Issues**
- **Issue:** `LiveDemo` example uses invalid `override` modifier
- **Error:** `TS4112: This member cannot have an 'override' modifier because its containing class 'LiveDemo' does not extend another class`
- **File:** `examples/google/live/index.ts:50`
- **Fix:** Remove the `override` modifier or extend a base class

#### 6. **Type Inference Edge Cases**
- **Issue:** Some generic type parameters causing inference ambiguity
- **Affected Areas:**
  - `ActionOutputs` type extraction with `never` parameter
  - `ProcessorOutputs` type extraction
- **Status:** Code works but type hints may be incomplete in some editors

### 📊 Test Status

**Current:** ❌ Tests cannot run - compilation fails
**Target:** ✅ All tests passing

**Test Files:**
- ✓ `content/content_test.ts` - 2 test suites
- ✓ `content/mime_test.ts` - 2 test suites
- ✓ `content/prompt_test.ts` - 2 test suites, 12+ test cases
- ✓ `actions/evergreen/net_test.ts` - 4+ test suites, complex network tests
- ✓ `actions/evergreen/run_test.ts` - 3+ test suites, run operation tests
- ✓ `testing/test_utils.ts` - Jasmine matchers (not yet run)

---

## Development Workflow

### Setup

```bash
npm install                    # Install all dependencies
npm run build                  # Build everything
npm start                      # Dev mode with hot reload on http://localhost:5432
npm test                       # Run test suite
npm run fix                    # Auto-fix ESLint issues
```

### Build Process

```
Source Files (TypeScript)
    ↓
[1] tsc → Type checking & declaration files
[2] esbuild → ESM bundle (actionengine.js)
[3] cat node.js.polyfill → ESM bundle → Node.js bundle (actionengine.node.js)
[4] Rollup → Bundle type definitions (actionengine.d.ts)
    ↓
Dist Output
    ├── actionengine.js          (ESM for browsers)
    ├── actionengine.node.js     (ESM for Node.js with polyfills)
    ├── actionengine.d.ts        (TypeScript definitions)
    ├── *.js.map                 (Source maps)
    └── [individual .js/.d.ts]   (Emitted source files)
```

### Export Structure

**Browser (ESM):**
```javascript
import * from '@google/actionengine';
// or
import { actions, sessions, content } from '@google/actionengine';
```

**Node.js (ESM with polyfills):**
```javascript
import * from '@google/actionengine/node';
```

**TypeScript:**
```typescript
import type { Action, Session, Chunk } from '@google/actionengine';
```

---

## Next Steps & Roadmap

### Immediate (Blocker Fixes)

1. **Fix TypeScript Configuration** ⚠️ **CRITICAL**
   - [ ] Update `tsconfig.json` to properly resolve Jasmine types
   - [ ] Consider splitting into separate tsconfigs for main code vs tests
   - [ ] Or: Update type roots to include test type definitions

2. **Fix Type Compatibility Issues**
   - [ ] Resolve SharedArrayBuffer/Uint8Array → BlobPart compatibility
   - [ ] Test with different TypeScript/DOM lib versions
   - [ ] Add type assertions if necessary in `content.ts` and `video.ts`

3. **Install Missing Dependencies**
   - [ ] Run `npm install` to fetch @google/genai and lit
   - [ ] Verify all peer dependencies are available

4. **Fix Example Code**
   - [ ] Remove invalid `override` modifier from `LiveDemo`
   - [ ] Ensure all examples compile and run

5. **Get Tests Passing**
   - [ ] Fix compilation errors in test files
   - [ ] Run full test suite: `npm test`
   - [ ] Aim for >90% pass rate

### Short-term (Quality & Documentation)

6. **Documentation**
   - [ ] Expand README.md with examples and quick start
   - [ ] Create API documentation from JSDoc comments
   - [ ] Add architecture diagrams for streaming system
   - [ ] Document middleware pattern with examples

7. **Code Quality**
   - [ ] Address ESLint warnings
   - [ ] Improve type inference in complex generics
   - [ ] Add more inline JSDoc documentation
   - [ ] Consider code coverage reporting

8. **Examples**
   - [ ] Verify Google GenAI example works end-to-end
   - [ ] Verify Google Drive example works end-to-end
   - [ ] Verify Evergreen network example works
   - [ ] Add more example use cases (audio processing, custom actions, etc.)

### Medium-term (Feature Completeness)

9. **API Maturity**
   - [ ] Stabilize core interfaces (Chunk, Stream, Action, Session)
   - [ ] Add error handling patterns throughout
   - [ ] Document breaking change policy

10. **Additional Integrations**
    - [ ] WebSocket support for remote sessions
    - [ ] Browser-native media handling
    - [ ] Additional Google API integrations

11. **Performance**
    - [ ] Benchmark streaming performance
    - [ ] Profile memory usage with large streams
    - [ ] Optimize hot paths

### Long-term (Production Readiness)

12. **Stability**
    - [ ] Publish first stable release (1.0.0)
    - [ ] Semantic versioning
    - [ ] Long-term support guarantees

13. **Ecosystem**
    - [ ] Official plugins/extensions
    - [ ] Community contributions
    - [ ] Integration with popular frameworks

---

## Key Design Decisions

### 1. Streaming-First Architecture
The library prioritizes **lazy, composable streams** over eager data loading:
- **Why:** Enables efficient handling of unbounded data (audio/video streams, API responses)
- **Tradeoff:** More complex mental model than promise-based APIs

### 2. Generic Type System
Heavy use of TypeScript generics for **type-safe input/output contracts**:
- **Why:** Enables compile-time verification of action compatibility
- **Tradeoff:** Steep learning curve; occasional type inference issues

### 3. Middleware Pattern for Sessions
Sessions support middleware for **extensibility without modifying core**:
- **Why:** Enables logging, monitoring, security injection without coupling
- **Tradeoff:** Adds complexity to session initialization

### 4. Chunk-based Processing
All data processed as labeled **[key, Chunk]** tuples in processors:
- **Why:** Supports multiplexing multiple data streams (audio + video + text)
- **Tradeoff:** Requires understanding of channel semantics

### 5. Separate ESM Builds for Browser & Node.js
Two bundles with different polyfills:
- **Why:** Browser (Blob polyfill) vs Node.js (stream polyfill) have different needs
- **Tradeoff:** Maintenance of two build artifacts

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines.

**Quick Start:**
1. Clone repo and create feature branch
2. Make changes with `npm start` for hot reload
3. Run `npm test` to verify all tests pass
4. Run `npm run fix` to auto-fix linting
5. Submit PR with description of changes

**Testing Requirements:**
- All new code must have corresponding tests
- Tests must pass: `npm test`
- Linting must pass: `npx eslint '**/*.ts'`

---

## Useful Commands

```bash
# Development
npm start                      # Watch mode + dev server on :5432

# Building
npm run build                  # Full build (types + bundles)
npm run build:bundle          # ESM bundle only
npm run build:node            # Node.js bundle with polyfills
npm run build:typings         # Type declarations

# Testing
npm test                       # Run all tests (must compile first)
npm run test:watch            # Watch mode for tests

# Code Quality
npm run fix                    # Auto-fix ESLint issues
npx eslint '**/*.ts'          # Check linting
npx tsc --noEmit              # Type-check without emitting

# Publishing
npm run publish               # Build for publication
npm version patch             # Bump patch version
npm version minor             # Bump minor version
```

---

## File Naming Conventions

- `*.ts` - TypeScript source files
- `*_test.ts` - Test files (Jasmine)
- `index.ts` - Module entry points
- `*.d.ts` - Generated type definitions (do not edit)
- `*.js` - Generated JavaScript (do not edit)

---

## Dependencies Overview

**Production:**
- `@google/genai@^0.2.0` - Google Generative AI client
- `ws@^8.18.0` - WebSocket support
- `blob-polyfill@^9.0.20240710` - Browser blob support in Node

**Development (Key):**
- `typescript@^5.7.3` - Language & type checking
- `esbuild@>=0.25.0` - Fast bundler
- `jasmine@^5.2.0` - Testing framework
- `eslint@^9.19.0` - Linting
- `rollup@^4.24.0` - Type definition bundling
- `lit@^3.2.1` - Web components (examples)
- `react@^19.0.0` - UI framework (examples)
- `tailwindcss@^4.0.6` - Styling (examples)

---

## Related Resources

- **GitHub:** https://github.com/google-deepmind/actionengine-ts
- **License:** Apache 2.0 ([LICENSE](./LICENSE))
- **Contributing:** [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## Notes for Future Developers

1. **The test system is the source of truth** - Tests document expected behavior
2. **Generics are powerful but confusing** - Add comments explaining type parameters
3. **Stream memory usage can be surprising** - Consider unbounded growth with `write()` calls
4. **TypeScript strict mode is strict** - Embrace it; errors catch real bugs
5. **Examples are documentation** - Keep them simple and well-commented

---

*This guide is maintained alongside the codebase. Please update it when architecture changes.*
