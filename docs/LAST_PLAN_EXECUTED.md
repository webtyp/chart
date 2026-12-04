---
PLAN: "test: webtyp/pdf v0.1.51 — files are an argument of LoadDeclared and NewDocument"
EXECUTOR: local
REVIEWER: none
---

> Read AGENTS.md at the repo root before any change.
> **Finish by yourself:** when the delivery check passes, stop and report; never ask whether to proceed. Never run
> `git reset`, `git restore`, `git checkout -- <file>` or `git stash`. Do not commit or publish: the owner publishes.

# Plan: `chart` up to date with `webtyp/pdf` v0.1.51

## Why

`webtyp/pdf` v0.1.51 (published 2026-12-04) takes where a document reads and writes as an argument; the test of this
repo still uses the old calls. Only the test changes; the chart packages use `pdf.Canvas`, which did not change.

| Before (removed) | Now |
|---|---|
| `pdf.LoadDeclared(d)` | `pdf.LoadDeclared(d, disk.Files{})` |
| `pdf.NewDocument(tf)` | `pdf.NewDocument(tf, disk.Files{})` |

## Tools

```bash
go install webtyp.com/devflow/cmd/gotest@latest
export PATH="$PATH:$(go env GOPATH)/bin"
```

## Stage 1 — dependencies

```bash
go get webtyp.com/pdf@v0.1.51 webtyp.com/disk@v0.1.0
go mod tidy
```

Never write `go.mod`/`go.sum` lines by hand; if a module cannot be fetched, stop and say so.

## Stage 2 — apply the verified diff

Compiled and tested (`gotest` ✅) against `webtyp/pdf` v0.1.51. Save it as `/tmp/pdf051.diff`, run
`git apply /tmp/pdf051.diff`. File: `tests/chart_test.go`.

```diff
diff --git a/tests/chart_test.go b/tests/chart_test.go
index 8092996..1a5d38c 100644
--- a/tests/chart_test.go
+++ b/tests/chart_test.go
@@ -6,6 +6,7 @@ import (
 	"path/filepath"
 	"strings"
 	"testing"
+	"webtyp.com/disk"
 
 	"webtyp.com/chart/bar"
 	"webtyp.com/chart/line"
@@ -32,12 +33,12 @@ func TestCharts(t *testing.T) {
 	fontDir := getFontDir(t)
 
 	d := font.Declare("Roboto", fontDir)
-	tf, err := pdf.LoadDeclared(d)
+	tf, err := pdf.LoadDeclared(d, disk.Files{})
 	if err != nil {
 		t.Fatalf("loading typeface: %v", err)
 	}
 
-	doc := pdf.NewDocument(tf)
+	doc := pdf.NewDocument(tf, disk.Files{})
 	doc.AddPage()
 
 	doc.SetDrawingFont("B", 16)
```

## Delivery check

`gotest` green (vet, style, race, tests). Report the `gotest` line and the files changed.

| Stage | Files |
|---|---|
| 1 | `go.mod`, `go.sum` |
| 2 | `tests/chart_test.go` |
