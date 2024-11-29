# Development process
## Git
- feature branches, no commits to main
- merging into main with approved PR
- PRs: Title should be e.g. `#5: Do fancy stuff` for a PR related to issue #5

## Code formatting
- pre-commit
- black for python

## Documentation
- this Wiki
- README-files
- more tools if needed

## Testing
- to be discussed

```mermaid
flowchart LR
    id1([create feature branch])
    id2([work!])
    id3([create PR])
    id4([merge PR])
    id1 --> id2 --> id3 --> id4
```