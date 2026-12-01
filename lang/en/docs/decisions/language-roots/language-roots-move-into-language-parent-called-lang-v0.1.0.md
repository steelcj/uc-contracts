# language-roots-move-into-language-parent-called-lang

## Description

Language root directories (for example `en/`, `fr/`, `en-ca/` or `en-CA/`) currently sit in the project root. As languages are added, the project root fills up with them over time.

To keep the project root clean, every language root, with all of its contents, moves into a single parent directory called `lang/`. The directory name is kept exactly as it is. For example, in a repository with `en/docs` and `en-CA/docs`, the new locations are `lang/en/docs` and `lang/en-CA/docs`.

### Language root

A language root is a directory directly in the project root whose name is a language tag: a two or three letter language code (`en`, `fr`, `fil`), optionally followed by a hyphen and a region or script subtag (`en-ca`, `en-CA`, `pt-BR`, `zh-Hant`), in any letter case.

## Prompt

````markdown
Move every language root in this repository into `lang/`.

A language root is a directory directly in the repository root whose name is a language tag: a two or three letter language code, optionally followed by a hyphen and a region or script subtag, in any letter case. Examples: `en`, `fr`, `en-ca`, `en-CA`, `pt-BR`, `zh-Hant`.

1. Find the language roots
   * Look only at directories directly in the repository root. Do not move language directories nested deeper, such as `docs/en/`.
   * List the candidates and wait for my confirmation before moving anything. Some names that look like language codes are often not language roots (for example `ts/`, `id/`, `ml/`, `it/`, `cs/`); flag any candidate whose contents do not look like language content.
2. Move them
   * Move each confirmed language root, with all of its contents, to `lang/<language-root>/`, keeping the directory name exactly as it is, including its letter case. `en-CA/` becomes `lang/en-CA/`, not `lang/en-ca/`.
   * Use `git mv` so file history follows the move.
   * If `lang/` already exists, add to it. If `lang/<language-root>/` already exists, stop and report the conflict rather than merging.
3. Update references
   * In the moved files, fix relative links that point outside their own language root, since they are now one directory deeper. Links within the same language root do not change.
   * Elsewhere in the repository, fix links and paths that point into a moved language root: documents, README files, site and build configuration, scripts, CI workflows, `.gitignore` and similar.
   * Leave external URLs and earlier changelog entries unchanged.
   * Report any reference you could not resolve.
4. Add a changelog entry
   * Add the entry under `## [Unreleased]` in `CHANGELOG.md`. If there is no `## [Unreleased]` section, add one above the most recent release. If there is no `CHANGELOG.md`, stop and ask.
   * List only the language roots that were actually moved, in this format:

     ```markdown
     ### Language roots moved into `lang/`

     * `en/` has been moved to `lang/en/`
     * `en-CA/` has been moved to `lang/en-CA/`
     * In order to support multiple languages without cluttering the project root, all language roots are now located in `lang/`. For example, `lang/en/docs`.
     ```

5. Report back
   * Each move made, as old path to new path.
   * Each file whose references were updated.
   * Any candidates skipped, conflicts found or references left unresolved.
````
