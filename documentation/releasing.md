# Releasing Taylor

Create a pull request and use the following template:

```
## Releasing Taylor <VERSION>

- **Checks**
  - [ ] Create this pull request
  - [ ] Update the changelog heading
  - [ ] Update `include/version.hpp`
  - [ ] Export `taylor` and attach the builds
  - [ ] Run `taylor new` on:
    - [ ] Linux
    - [ ] Windows
    - [ ] OSX
      - [ ] ARM
      - [ ] x64
  - [ ] Export an example game and attach the builds
  - [ ] Run the example games on:
    - [ ] Linux
    - [ ] Windows
    - [ ] OSX
      - [ ] ARM
      - [ ] x64
    - [ ] Web
      - [ ] Chrome
      - [ ] Firefox
  - [ ] Export the benchmark and attach the builds
    - [ ] Linux (Score: <RESULT>)
    - [ ] Windows (Score: <RESULT>)
    - [ ] OSX
      - [ ] ARM (Score: <RESULT>)
      - [ ] x64 (Score: <RESULT>)
    - [ ] Web
      - [ ] Chrome (Score: <RESULT>)
      - [ ] Firefox (Score: <RESULT>)
  - [ ] Write a release blog
- **Release**
  - [ ] Merge this pull request
  - [ ] Tag the commit
  - [ ] Push the tag
  - [ ] Publish the blog post
  - [ ] Add a link to the migration document to the website
- **Post Release**
  - [ ] Add an `Unreleased` section to `CHANGELOG.md`
  - [ ] Update `include/version.hpp`
```
