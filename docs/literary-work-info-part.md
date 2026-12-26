# Literary Work Info Part

Essential information about a literary work.

🔑 `it.vedph.itinera.literary-work-info`

- `languages`\* (`string[]`): the language(s) used in the work.
- `genre`\* (`string`): the genre the work belongs to.
- `metres` (`string[]`): the metre(s) used in the work.
- `strophes` (`string[]`): the strophic structure(s) used in the work.
- `isLost` (`boolean`): true if this work is lost.
- `authorIds` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): the author ID(s).
- `titles`\* (🧱 [`AssertedTitle[]`](asserted-title.md)): the work's title(s).
- `note` (`string`): an optional note.

## Thesauri

- `languages`: 📚 `literary-work-languages`
- `genre`: 📚 `literary-work-genres`
- `metres`: 📚 `literary-work-metres`
- `authorIds.scope`: 📚 `asserted-id-scopes`
- `authorIds.tag`: 📚 `asserted-id-tags`
- `authorIds.assertion.tag`: 📚 `assertion-tags`
- `authorIds.assertion.references.type`: 📚 `doc-reference-types`
- `authorIds.assertion.references.tag`: 📚 `doc-reference-tags`
- `titles.language`: 📚 `literary-work-languages`
- `titles.assertion.tag`: 📚 `assertion-tags`
- `titles.assertion.references.type`: 📚 `doc-reference-types`
- `titles.assertion.references.tag`: 📚 `doc-reference-tags`

`literary-work-genres` is hierarchical.
