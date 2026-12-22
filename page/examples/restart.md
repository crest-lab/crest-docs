---
layout: default
title: "Restarting a Conformational Search"
parent: "Sampling Applications"
grand_parent: "Examples and Guides"
nav_order: 6
toc: false
summary: "How to resume an interrupted iMTD-GC, iMTD-sMTD or entropy-mode conformational search from its last checkpoint."
permalink: /page/examples/restart.html
---

# {{page.title}}
{: .no_toc }

{{ page.summary }}
{: .fs-6 .fw-300 }

<span class="label label-green">CREST 3.1</span>

---

## The checkpoint mechanism

Conformational searches can run for a long time, and a run that is killed by a
walltime limit, a node failure, or a stray <kbd>Ctrl</kbd>+<kbd>C</kbd> used to mean
starting over from scratch.
Since CREST 3.1, the [iMTD-GC]({{site.baseurl}}/page/overview/workflows.html#imtd-gc-algorithm) (`--imtdgc`),
the iMTD-sMTD (`--v4`) and the [entropy mode]({{site.baseurl}}/page/examples/entropy.html) (`--entropy`) workflows write a small
checkpoint file called `crest.restart` at every stage boundary of the algorithm.
{: .text-justify }

The checkpoint is a plain text file recording *where* the algorithm was, not *what* it
found. No ensemble data is stored in it. The actual structures stay in the
backup files (`.cre_*.xyz`) that CREST writes anyway after each metadynamics iteration:
{: .text-justify }

{% capture restart_file %}
# CREST restart checkpoint - do not edit manually
version 1
runtype 2
main_iter 0
mtd_iter 2
nmetadyn 12
stage mtd_loop
last_file .cre_2.xyz
elowest        -34.376274418000000
eprivious        -34.376274418000000
{% endcapture %}
{% include codecell.html content=restart_file %}

The `stage` entry is the important one. It can take the following values:
{: .text-justify }

| `stage` | meaning |
|:---|:---|
| `mtd_trj` | an MTD trajectory was written, but its (re-)optimization is incomplete |
| `mtd_loop` | an MTD iteration finished completely, including sorting |
| `post_collect` | the MTD loop is done and all ensembles were collected and sorted |
| `entropy_smtd` | `--v4` and `--entropy` only: the MTD loop and the collection are done, and the static MTD (sMTD) iterations have started. The entry is updated after each sMTD iteration |
| `done` | the run completed; the file is removed |

Because the checkpoint refers to files in the working directory, a restart **must** be
started from the same directory as the original run, with the same input structure.
{: .text-justify }

The `runtype` entry identifies the workflow that wrote the checkpoint (`2` for iMTD-GC,
`22` for `--v4`, `222` for `--entropy`). A checkpoint is only used by the same workflow:
a `crest.restart` file written by `--v4` is ignored by `--entropy` and by `--imtdgc`, and
*vice versa*, and the run starts from the beginning.
{: .text-justify }

{% include important.html content="Do not edit <code>crest.restart</code> by hand and do not delete the <code>.cre_*.xyz</code> backup files. If the ensemble file referenced by <code>last_file</code> is missing, CREST will stop with an error and ask you to delete <code>crest.restart</code> and start over." %}

---

## Example

We use the alanineglycine molecule from the
[standard conformational search example]({{site.baseurl}}/page/examples/example_1.html) again.
The search is started as usual:
{: .text-justify }

{% include command.html cmd="crest struc.xyz --imtdgc --gfn2 --alpb h2o -T 4 > crest.out" %}

Assume the job is killed during the third metadynamics iteration.
The working directory then contains the backup ensembles of the completed iterations
together with the checkpoint file:
{: .text-justify }

{% capture dir_listing %}
$ ls
.cre_1.xyz  .cre_2.xyz  coord  crest.restart  crest.out  struc.xyz  ...
{% endcapture %}
{% include codecell.html content=dir_listing %}

To resume, simply issue the **same command again** in the **same directory**:
{: .text-justify }

{% include command.html cmd="crest struc.xyz --imtdgc --gfn2 --alpb h2o -T 4 >> crest.out" %}

CREST detects the checkpoint and reports it right after the header:
{: .text-justify }

{% capture restart_out %}
  :::::::::::::::::::::::::::::::::::::::::::::::::::::::::
  RESTART DETECTED (crest.restart)
   runtype  : iMTD-GC
   stage    : mtd_loop
   MTD iter : 2 (MAINLOOP 0)
   last file: .cre_2.xyz
   elowest  :        -34.3762744180
  :::::::::::::::::::::::::::::::::::::::::::::::::::::::::
{% endcapture %}
{% include codecell.html content=restart_out %}

The already completed metadynamics iterations are skipped, the lowest structure found so
far is restored as the new reference geometry, and the search continues with iteration 3.
Once the run finishes successfully, `crest.restart` is deleted automatically, so no stale
checkpoint is left behind for the next calculation in that directory.
{: .text-justify }

{% include note.html content="The restart resumes at the granularity of the algorithm's stages. Work done <i>within</i> an unfinished stage (for example, the multilevel optimization of a trajectory that was interrupted halfway) is repeated. If the interruption happened after the MTD loop, at the <code>post_collect</code> stage, CREST picks up directly at the final optimization steps." %}

---

## Restarts in `--v4` and `--entropy`

The two iMTD-sMTD based workflows use the same checkpoints as iMTD-GC for the metadynamics
loop, plus the `entropy_smtd` stage for the static metadynamics that follow it.
Two points differ from iMTD-GC:
{: .text-justify }

- A run that is resumed at the `entropy_smtd` stage does not repeat the metadynamics loop
  and the collection of the ensembles. The static MTD iterations themselves start again
  with the first iteration.
- If the static MTDs (or, in `--v4`, the X-H rotor sampling) find a conformer below the
  current minimum, CREST restarts the search from this structure by itself. The checkpoint
  is deleted at this point, since it refers to files of the discarded round, and new
  checkpoints are written as the repeated search proceeds. A job that is killed directly
  after such an internal restart therefore resumes at an earlier stage than the output
  might suggest, or starts from the beginning if no new checkpoint was written yet.

---

## Disabling the restart

The checkpointing is active by default. It only writes a few hundred bytes and does not
change the results of a completed run, but it can be turned off entirely with
`--norestart`:
{: .text-justify }

{% include command.html cmd="crest struc.xyz --imtdgc --gfn2 --alpb h2o -T 4 --norestart" %}

With this flag no `crest.restart` file is written, and an existing one is ignored.
Use it if you deliberately want to start a fresh search in a directory that still contains
files from a previous, interrupted run.
{: .text-justify }
