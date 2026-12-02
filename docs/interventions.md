# mechababs — interventions

The reconciler ([overview.md](overview.md)) advances a cell that is going well, and leaves one alone when it is not.
It does not paper over a problem or retry its way past it.
Recovery is a human act, and mechababs' job is to make that act provenance-safe: the intervention is recorded, not smoothed away.
Messy science is unavoidable, so the study captures the mess honestly instead of pretending the run was clean.

Three things you do when a cell is not going well: find out what failed, repair the derivative in place, or change the code or config and redo the cell.

## Finding the failure

When a cell's jobs end without results, `iterate` says so and does not merge:

```
!! sourcedata/ds000001 / MRIQC-24.0.2: 3 job(s) FAILED — NOT merging.
```

Nothing is written; the flag is this iterate's reading of babs's live counts, and the next iterate reads them again.
`mechababs status` shows the cell as `FAILED`, and `mechababs jobs --failed` lists each failed job with its subject, SLURM id, and the directory its logs are in.
Read the log, decide what happened, then pick one of the two repairs below.

A transition itself can also fail or refuse: a `babs init` that dies partway, a member study whose lock copy is behind the superstudy's, a recorded command rerun by hand against a cell that has moved on.
The `datalad run` then saves nothing, and the con/duct records of the attempt are left untracked in the campaign dir's `duct/<cell>/`, so the next `iterate` refuses to start on the dirty study until you have looked.
Its `stderr` and `stdout` files hold what the transition printed; `info.json` holds its exit code, wall time and peak memory.
Keep them, so the study records that the attempt happened, or delete them; either way the reconciler resumes.

```bash
datalad save -r -d . -m "duct records of the refused scaffold" .mechababs/campaigns/<label>/duct/<cell>   # at a study
datalad save -r -d . -m "duct records of the refused scaffold" <member>/.mechababs/campaigns/<label>/duct/<cell>   # at a superstudy
```

The superstudy form is path-scoped through the member, so it lands one commit in the member and one at the superstudy; a save in the member alone would leave the superstudy's gitlink behind, which the next iterate reads as drift.

## Per-job surgery: repair a derivative in place

When a job failed for a reason a human has to fix, such as an out-of-memory kill or a walltime too short, the derivative is repaired rather than redone.
`<derivative>` below is its path from the root of the configured level: `derivatives/<name>` at a study, `<member>/derivatives/<name>` at a superstudy.
Run the steps one at a time and check each succeeded before the next: a failed save followed by a push and a submit runs the job on the old version.
Every edit is saved and pushed, whichever file it touches.

1. Edit the file inside the derivative:
   - a resource, in the job script `<derivative>/code/participant_job.sh`: `#SBATCH --mem=24G` becomes `40G`, or `#SBATCH --time=2-00:00:00` becomes `5-00:00:00`;
   - an app flag, in `<derivative>/code/<container>_zip.sh`, where `<container>` is the app config's `mechababs.container.name` (for example `bids-fmriprep`).
2. From the level's root, save with every edited file named:
   ```bash
   datalad save -d . -m "<why>" <derivative>/code/<edited file>
   ```
   This commits in the derivative, then records its new commit in each dataset above it, one commit per level; clean sibling cells are untouched.
   Name the files, not only the derivative: `datalad save -d . <derivative>` compares only the derivative's recorded commit, so it leaves your edit uncommitted, and its attempt to commit nothing walks every subdataset, which can take minutes at a superstudy.
3. Push to both RIAs:
   ```bash
   datalad push -d <derivative> --to input
   datalad push -d <derivative> --to output
   ```
   The job clones the input RIA, runs the app from that clone, and branches its results from that commit.
   So without the push an app-flag edit silently does not take effect, and no edit enters the history each new result records.
4. With the campaign selected (`source .mechababs/campaigns/<label>/env.sh`, which puts the campaign's own babs on `PATH`), `babs submit <derivative>` resubmits only the jobs without results, leaving the successful ones alone.
5. `mechababs iterate` re-derives the cell's state on the next iterate; the earlier flag was a per-iterate reading, not a persisted state, so once the jobs succeed the cell merges.

**Provenance consequence:** the derivative is deliberately heterogeneous, some subjects at the old setting and some at the new, and the recorded config no longer reproduces every job.
That is what makes the intervention worth recording, and why the edit is a commit in the derivative's own history rather than a hand fix.

## Changing the code or config, and redoing a cell

The campaign's environment and configs are mutable through git history: edit, commit, and the change reaches every cell scaffolded from then on.
A cell that is already scaffolded keeps what babs baked into it at init, so a change does not reach it until it is redone.

**To bump mechababs or babs**, edit the pin in `.mechababs/campaigns/<label>/pyproject.toml` (the `rev` lines under `[tool.uv.sources]`) and run `mechababs campaign update-env`.
It re-resolves the lock, installs it into the campaign venv, and commits both; the lock's history is the record of which code ran when.
At a superstudy, follow it with `campaign update-env --study <member>` for each member study whose remaining work should move onto the new environment.

**To change an app or cluster config**, edit the copy in `.mechababs/campaigns/<label>/` and commit it.

**To redo a cell** under the new code or config, retire its derivative and let the next iterate re-scaffold it:

```bash
mechababs retire-derivative derivatives/<name> --path /scratch/retired   # keep the evidence
mechababs retire-derivative derivatives/<name> --remove                  # or discard it
mechababs iterate
```

`--path` archives the derivative, with its logs, history and run records, at a directory that must be outside the study; `--remove` deletes it.
Either way the cell is reset in the same transition, and its next scaffold uses whatever the campaign now declares.
The details of both flags are in the [reference](reference.md#retire-derivative).

So a mechababs bump takes effect on the next iterate for cells not yet scaffolded, while reaching a scaffolded cell always means retire and re-scaffold.
That asymmetry is not visible from the layout, and it is the step most often missed.
