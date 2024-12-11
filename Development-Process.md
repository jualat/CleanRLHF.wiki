# Development process
## Git
- feature branches, no commits to main
- feature branch titles should have issue ids in their name
- merging into main with approved PR
- PRs: Title should be e.g. `#5: Do fancy stuff` for a PR related to issue #5

## Handling poetry.lock
1. merge main if another PR got merged before your feature branch was created
2. if the dependencies have changed, execute `poetry lock`
3. Test you code
4. commit the new `poetry.lock`

## Code formatting
- `pre-commit`
- `black` for python

## Documentation
- this Wiki
- README-files
- inline comments for short comments on specific code parts
- more tools if needed

## Testing
- to be discussed

```mermaid
flowchart LR
    id1([create feature branch])
    id2([work!])
    id3([create PR])
    id4([get approval])
    id5([merge PR])
    id6([solve problems])
    id1 --> id2 --> id3 --> id4 --> id5
    id3 --> id6 --> id4
```