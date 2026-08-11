# Learning Go — Notes & Exercises

Notes and code written while working through _Learning Go, 2nd Edition_ by Jon Bodner (O'Reilly).

## Layout

Each chapter gets a directory as I reach it:

- `chNN-slug/notes.md` — chapter notes (key takeaways, gotchas, open questions)
- `chNN-slug/examples/<topic>/` — small runnable programs from the reading: `go run ./chNN-slug/examples/<topic>`
- `chNN-slug/exercises/exN/` — end-of-chapter exercises with tests: `go test ./...`

Chapter 10 demos require standalone modules; nested `go.mod` dirs there are excluded from this root module automatically.

## Progress

- [x] Ch 1: Setting Up Your Go Environment — `ch01-setup/`
- [ ] Ch 2: Predeclared Types and Declarations — `ch02-predeclared-types/`
- [ ] Ch 3: Composite Types — `ch03-composite-types/`
- [ ] Ch 4: Blocks, Shadows, and Control Structures — `ch04-blocks-shadows-control/`
- [ ] Ch 5: Functions — `ch05-functions/`
- [ ] Ch 6: Pointers — `ch06-pointers/`
- [ ] Ch 7: Types, Methods, and Interfaces — `ch07-types-methods-interfaces/`
- [ ] Ch 8: Generics — `ch08-generics/`
- [ ] Ch 9: Errors — `ch09-errors/`
- [ ] Ch 10: Modules, Packages, and Imports — `ch10-modules-packages-imports/`
- [ ] Ch 11: Go Tooling — `ch11-go-tooling/`
- [ ] Ch 12: Concurrency in Go — `ch12-concurrency/`
- [ ] Ch 13: The Standard Library — `ch13-standard-library/`
- [ ] Ch 14: The Context — `ch14-context/`
- [ ] Ch 15: Writing Tests — `ch15-writing-tests/`
- [ ] Ch 16: Here Be Dragons: Reflect, Unsafe, and Cgo — `ch16-reflect-unsafe-cgo/`
