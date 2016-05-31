H4 has a single executable, `hmmer`, which takes a `<command>` as its first option:

```bash
   % hmmer <command> [<options>] [<args..>]
```

The commands, and their HMMER3 analogs:


|  command    |   description                          |  H3 analog                    |
|-------------|----------------------------------------|-------------------------------|
| __help__    | show help and usage info               | `<program> --help`
| __version__ | show version info                      | `<program> --version`
|
| __build__   |  build a protein model                 | hmmbuild 
|
| __palign__  |  align protein sequences to protein profile  | hmmalign
| __nalign__  |  align DNA sequences to DNA profile          | hmmalign
| __talign__  |  align DNA sequences to protein profile
| __galign__  |  align genomic seqs to protein profile
|
| __psearch__ |  seq database search: protein->protein |  hmmsearch, phmmer, jackhmmer 
| __nsearch__ |  seq database search: DNA->DNA         |  nhmmer 
| __tsearch__ |  seq database search: protein->DNA     | 
| __gsearch__ |  seq database search: protein->genome  | 
| 
| __pscan__   |  profile database search: protein->protein  | hmmscan
| __nscan__   |  profile database search: DNA->DNA          | nhmmscan
| __tscan__   |  profile database search: DNA->protein
| __gscan__   |  profile database search: genomic->protein
| 
| __daemon__  |  search daemon | hmmpgmd
| 
| __compare__ |  profile/profile comparison 
|
| __sample__  |  sample sequences from a profile         | hmmemit
| __logo__    |  make a graphical logo from a profile    | hmmlogo
|
| __apress__  |  index, compress alignment database | esl-afetch --index
| __mpress__  |  index, compress profile database   | hmmpress
| __spress__  |  index, compress sequence database  | esl-sfetch --index; esl_dsqdata_example
| 
| __afetch__  |  fetch alignment from alignment database | esl-afetch
| __mfetch__  |  fetch profile from profile database     | hmmfetch
| __sfetch__  |  fetch sequence from sequence database   | esl-sfetch
| 
| __astat__   |  show statistics for alignment database  | esl-alistat
| __mstat__   |  show statistics for profile database    | hmmstat
| __sstat__   |  show statistics for sequence database   | esl-seqstat
| 
| __aconvert__ | convert alignment(s) to another format  | esl-reformat
| __mconvert__ | convert profile(s) to another format    | hmmconvert
| __sconvert__ | convert sequence(s) to another format   | esl-reformat


A prefix of `p`, `n`, `t`, or `g` on a search/align program indicates
protein/protein, nucleic/nucleic, translated nucleic/protein, and
genomic (gene structure+translated)/protein comparison.

A prefix of `a`, `m`, or `s` on a dataset program indicates a dataset
of alignments, models (profiles), or single sequences.

Some standardized options:

| option    |  description                   | applies to commands
|-----------|--------------------------------|---------------------
| `-J <n>`  |  iterative search              | *search
| `-S`      |  query is a single sequence    | *search
| `-A`      |  query is a multiple alignment | *search; *compare
