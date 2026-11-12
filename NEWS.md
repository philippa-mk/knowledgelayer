# knowledgelayer 0.3.0

## Breaking: exported identifiers, a placeholder default, and a namespace of your own

This release changes `kl_export_skos()` and nothing else. **Every exported
file changes, and a script that exports may stop until it is updated.**
Nothing you have tagged changes: tags hold short ids, as before. Anything
another tool loaded from a 0.2.0 export should be reloaded from a new one.

What changed:

* **Two namespaces in place of one.** `base` is now for the shipped
  vocabulary only. Your office's own terms, your own schemes and exported
  projects go under `local_base`, your office's own address, which is
  required whenever the export includes any of them and has no default. In
  0.2.0 everything was written under one `base`, which put an office's names
  into the shared vocabulary's namespace.
* **`base` has a default.** The shipped vocabulary has no permanent web
  address yet, so by default its concepts are exported under a placeholder,
  `urn:oversight-vocab:core:` (`ft:noncompliance` becomes
  `urn:oversight-vocab:core:ft:noncompliance`). **Placeholder identifiers
  name nothing on the web and must not be cited.** The file says so in its
  first lines and in a note on each shared scheme, and `kl_export_skos()`
  says so in a message. If the vocabulary is given a permanent address, a
  later version can make that the default.
* **A scheme's identifier is shorter:** `<base>findings_typology`, where
  0.2.0 wrote `<base>scheme/findings_typology`.
* **Argument order:** `local_base` now comes before `projects`. Name
  `projects =` in your calls; a call that passed it by position stops with
  an error that says so.

Upgrading a script that exported under 0.2.0 with
`kl_export_skos(file, base = "https://your.domain/vocab/")`. No call
reproduces the 0.2.0 file. There are two routes, and they keep different
things:

* **Keep your own names.** Pass your old address as `local_base` and leave
  `base` out. Your office's terms and projects keep the identifiers they
  had. Every shipped concept moves to the placeholder, and schemes change.
* **Keep the shipped concepts' names.** Keep `base` at your old address and
  give a new, different address as `local_base`. The shipped concepts keep
  the identifiers they had (`<base>ft/noncompliance` is unchanged). Your
  office's own terms and projects move to the new address, and schemes
  change.

If your layer has no local terms and you export without projects, the old
call still runs; only the scheme identifiers differ.

Smaller changes to the export:

* `local_base` and `base` may not be the same address, and neither may sit
  inside the other. They are compared without regard to `http` or `https`,
  capital letters in the host name, or a closing `/` or `#`. A `local_base`
  in the placeholder's own `urn:` namespace is refused. Other spellings of
  one address (a port number, `www.`, encoded characters) are not detected.
  Nothing has to exist at either address, and the package never contacts
  them.
* An address may be a web address ending in `/` or `#`, or a `urn:` ending
  in `:`. Under a `urn:` the parts of a short id are joined with colons.
  Characters that cannot appear in an identifier in the file (spaces,
  `{ } | ^` and the like) are refused.
* The export also stops if two projects would get the same exported name.
* Each shared scheme carries a `dct:source` line naming this package and
  its version, and saying that the vocabulary is an independent open-source
  project, not an official standard.
* The export stops, with a message, if a local vocabulary file edited by
  hand redefines a shipped concept, or if a local term would get the same
  exported name as a project (a term whose id begins `project:`).

## Accessibility fix to the review page

* On the review page, a screen reader now says each verdict by its own word
  (TAKE, TWEAK and so on). Before, in VoiceOver with Safari, it read the
  verdict's long meaning in place of the word, because the meaning sat in a
  tooltip on the label. The meaning is still available: it is each choice's
  description, read from the key on the page. The tooltip on hover is gone;
  the key shows the same text. Pages made with `kl_review_page()` under
  0.2.0 keep the old behavior until they are made again.

# knowledgelayer 0.2.0

## A shared oversight vocabulary

* The package now ships a controlled vocabulary for oversight work
  (`inst/extdata/vocabulary.json`): 47 audit and oversight concepts, 11
  report types, 6 kinds of criteria, a 17-kind findings typology with
  crosswalks to the GAO Green Book, COSO, NIST and other standards, and 63
  program areas (9 top-level clusters and 54 areas within them, reviewed
  row by row). The program areas are starters, meant to be broadly
  applicable; offices add their own with `kl_vocab_import()`. Every crosswalk states its precision and when it was last
  checked against its source. `VOCABULARY.md` in the source says where
  it came from, what was removed, and its license (MIT, as for the code).
* Concepts are identified by short ids such as `ft:noncompliance`. Tags
  store short ids, never URIs, and no web address is built in.
* `kl_vocab()` lists the vocabulary, shipped and local together.
* `kl_resolve()` turns free text into a concept through preferred and
  alternative labels. It never guesses: no match is reported as
  `"no concept"`, and a term matching several concepts as `"ambiguous"`.
* `kl_vocab_extend()` adds an office's own terms in `knowledge/vocabulary.json`,
  layered over the shipped set, which is never edited.
* `kl_vocab_import()` loads an office's program areas from a CSV file
  (`id, prefLabel, altLabels, broader`). Every `broader` must resolve, and
  nothing is imported if any row fails.
* `kl_vocab_check()` reports dangling ids, cycles and duplicate labels.
* `kl_tag()` and `kl_tags()` tag projects, findings and decisions with concepts.
  Terms resolve in context: a finding's tags, like its `typology`, come from
  the findings typology only, and `scheme =` sets the context for others.
* `kl_export_skos()` writes the vocabulary as SKOS Turtle. Its `base`
  argument is required and has no default.

## Changes to existing functions

* `kl_add_project()` gains `concepts =`, and `kl_projects()` a `concepts` column.
* `kl_findings()` gains `typology =`, resolved within the findings
  typology. `kl_read_findings()` and `kl_review_page()` gain `path =`.
* The review page shows each finding's kind and its crosswalks, each
  labeled with its precision. Only a link to an exact item, principle or
  section is presented as a link to that point.
* `kl_find()` searches through synonyms: a term that resolves to a concept
  also matches the concept's other labels (as whole words) and projects
  tagged with it.
* `kl_link()` accepts the SKOS relations `"broader"`, `"narrower"` and
  `"related"` beside the five it had.

## Compatibility

* `projects.json` moves to schema `kl-projects/2` (each project gains a
  `concepts` list). Files from 0.1.0 load unchanged and are upgraded
  automatically the next time the registry is written. A file from a newer
  version is refused, not misread.
* A set of findings with no typology has the same fingerprint as in 0.1.0,
  so a review exported under 0.1.0 still matches its findings.
* The decision log, links and board files are unchanged.

## Build and release

* The R-CMD-check workflow installs R 4.1.3 and Rtools40 on Windows from
  CRAN's archive host, where CRAN moved them, and fails unless the R under test is the
  version the job names. That row takes its packages from a dated 2024
  package-manager snapshot, the last with R 4.1 Windows binaries of every
  dependency.
* Releases are built by a GitHub workflow (`release-tarball`), which fails
  if the tarball's `Packaged:` field names anyone but the GitHub runner.

## Install note

* On R 4.1 under Windows, CRAN no longer serves ready-built packages: the
  README and runbook say how to get `jsonlite` there.

## Fixes

* `inst/review/review-page.html` was missing from the 0.1.0 source import,
  so `kl_review_page()` could not find its template. Restored.

# knowledgelayer 0.1.0

* First release: project registry, links and single points of knowledge;
  the LG Inform Plus capability checklist; the review page, verdict check
  and pipeline gate; the hash-chained decision log; the board.
