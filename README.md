# A Thermodynamic Trap: the trap and the move

The paper is `paper.md`, with its references in `references.bib`. It is a generated release of the trap and the move from a longer work in progress; `source.lock.json` names the commit it was exported from and the hash of each exported file. Claims still owed a citation are marked `[needs citation]` in the text.

<!-- layers:begin -->
## Where this fits

A paper released on its own from a longer work in progress. The release is generated: a lock file names the commit it was exported from and the hash of every exported file, so a reader can confirm the text is exactly what was exported. It builds on a private paper series.
<!-- layers:end -->

## Two worked examples

**The release matches its lock.** Every exported file is hashed in `source.lock.json`, so one line checks the release against it:

    $ jq -r '.files | to_entries[] | "\(.value)  \(.key)"' source.lock.json | sha256sum -c
    paper.md: OK
    references.bib: OK

**An edit after export shows up.** The same command on a copy where one trailing space was added to `paper.md`:

    paper.md: FAILED
    references.bib: OK
    sha256sum: WARNING: 1 computed checksum did NOT match

A change to the released text belongs in the longer work and a fresh export, which writes a new lock; an edit made here instead fails this check.

The paper is licensed under CC BY 4.0; see `LICENSE`.
