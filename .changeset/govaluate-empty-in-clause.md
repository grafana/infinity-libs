---
"@grafana/infinity-framesql": patch
"@grafana/infinity-transformations": patch
---

🐛 **Bug Fix**: Expressions with an empty `in ()` list no longer panic. Filter and summarize expressions return an error, and a computed column gives null values. Updated `github.com/casbin/govaluate` to v1.11.0, which also gives the bitwise operators separate precedence levels: `&` is evaluated before `^`, and `^` before `|` (before, they were evaluated from left to right), so an expression that mixes them can give a different result
