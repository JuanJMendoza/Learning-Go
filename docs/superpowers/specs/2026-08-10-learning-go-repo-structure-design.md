# Learning Go (2nd ed.) Notes Repo — Structure Design

**Date:** 2026-08-10
**Status:** Approved

## Goal

A repo for notes and code snippets while working through *Learning Go, 2nd Edition* (Jon Bodner), optimized for learning: low friction to run book examples while reading, tests on exercises to verify retention, and per-chapter notes that stay next to the code they reference.

## Decisions

- **Workflow:** Book examples are small runnable `package main` programs (`go run`); end-of-chapter exercises are proper packages with tests (`go test`).
- **Module strategy:** One Go module at the repo root. Chapter directories are packages/subdirectories inside it. `go test ./...` from the root runs every exercise test; gopls needs no extra setup.
- **Notes:** One `notes.md` per chapter, co-located with that chapter's code.
- **Growth model:** Chapter directories are created when the reader reaches them, not scaffolded upfront. The root README lists all 16 chapters as a progress checklist.

## Layout

```
Learning-Go/
├── go.mod                        module github.com/JuanJMendoza/learning-go
├── .gitignore                    compiled binaries, test artifacts, IDE/OS junk
├── README.md                     chapter index with progress checkboxes
├── docs/superpowers/specs/       design docs (this file)
├── ch01-setup/
│   └── notes.md                  notes only — environment-setup chapter
├── ch02-predeclared-types/       (created when reached; pattern for all code chapters)
│   ├── notes.md
│   ├── examples/
│   │   └── <topic>/main.go       one dir per concept
│   └── exercises/
│       └── ex1/
│           ├── ex1.go
│           └── ex1_test.go
└── ... through ch16
```

## Conventions

- **Example programs:** `chNN-slug/examples/<topic>/main.go`, one directory per concept, named after the concept (`shadowing/`, `comma-ok/`) — never page numbers. Run with `go run ./chNN-slug/examples/<topic>`.
- **Exercises:** `chNN-slug/exercises/exN/` — each exercise is its own package `exN` with `exN.go` and `exN_test.go`. The 2nd edition has exercises at the end of every content chapter.
- **notes.md template** (seeded in `ch01-setup/notes.md`, copied forward):

  ```markdown
  # Chapter N: <Title>

  ## Key takeaways

  ## Gotchas & surprises

  ## Open questions

  ## Examples
  - [`examples/<topic>`](examples/<topic>/main.go) — what it demonstrates
  ```

- **Chapter 10 exception:** "Modules, Packages, and Imports" requires real standalone modules for its demos. Nested directories with their own `go.mod` under `ch10-modules-packages-imports/` are permitted; Go automatically excludes nested modules from the root module, so root-level `go test ./...` is unaffected.

## Chapter directory names

| Dir | Chapter |
|---|---|
| `ch01-setup` | Setting Up Your Go Environment |
| `ch02-predeclared-types` | Predeclared Types and Declarations |
| `ch03-composite-types` | Composite Types |
| `ch04-blocks-shadows-control` | Blocks, Shadows, and Control Structures |
| `ch05-functions` | Functions |
| `ch06-pointers` | Pointers |
| `ch07-types-methods-interfaces` | Types, Methods, and Interfaces |
| `ch08-generics` | Generics |
| `ch09-errors` | Errors |
| `ch10-modules-packages-imports` | Modules, Packages, and Imports |
| `ch11-go-tooling` | Go Tooling |
| `ch12-concurrency` | Concurrency in Go |
| `ch13-standard-library` | The Standard Library |
| `ch14-context` | The Context |
| `ch15-writing-tests` | Writing Tests |
| `ch16-reflect-unsafe-cgo` | Here Be Dragons: Reflect, Unsafe, and Cgo |

## Initial scaffold (implementation scope)

1. Install Go via Homebrew (`brew install go`) — Go is not currently installed; this is also chapter 1's subject matter.
2. `go mod init github.com/JuanJMendoza/learning-go` (go.mod pins whatever stable version Homebrew installs).
3. `.gitignore`: compiled binaries, `*.test`, coverage output, `.DS_Store`, IDE directories.
4. `README.md`: short description, how-to-run commands (`go run`, `go test ./...`), and the 16-chapter checklist linking to chapter dirs as they appear.
5. `ch01-setup/notes.md` seeded with the notes template.

## Out of scope

- Scaffolding chapters 2–16 upfront (created as reached).
- CI, linting config, or editor settings — can be added later if wanted (chapter 11 covers tooling; adding `go vet`/`golangci-lint` notes there is a natural fit).
