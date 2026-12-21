# Part 9 — Peak season

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

Black Friday is three weeks away, and the depot is getting ready for peak season:

- The operations lead has been planning **peak season for the pallet mover**: it will also work goods-in and
  packing, not just dispatch and the aisles. But they did it on their laptop, using an **old copy** of the pallet
  mover's settings from before its update: version 1.0.0, in **m/s**. Your pallet mover is on 1.0.1, in km/h. Their
  work is on the `part-9-ops-lead` branch.
- The forklift team wants to see the **peak-season speeds in km/h**.

This last part puts together everything you've learned. Each task says what to do and which part covered it, with
a hint. Try it yourself first; if you get stuck, open **Show me how**.

## Tasks

### 1. Check that Omni is your merge driver

You'll need Omni to merge the pallet mover. The `.gitattributes` line from part 8 is already in the repository, but
the `git config` settings belong to your copy only.

*Covered in: part 8, step 5.*

<details>
<summary>Show me how</summary>

Check whether the merge driver is set up:

```bash
git config --get merge.omni.driver
```

If that prints nothing, set it up again:

```bash
git config merge.omni.name "Omni semantic merge"
git config merge.omni.driver "omni merge --base %O --local %A --remote %B --out %A"
```

</details>

### 2. Bring in the peak-season pallet mover

Merge the operations lead's `part-9-ops-lead` branch. Their pallet mover is on version 1.0.0, in m/s; yours is on
1.0.1, in km/h.

*Covered in: part 8.*

> **Hint:** it's one `git merge` command. If Omni is your merge driver, there's nothing else to do.

<details>
<summary>Show me how</summary>

```bash
git merge part-9-ops-lead --no-edit
```

**AI assistant:**

> Merge the `part-9-ops-lead` branch into this one with git.

You should see:

```text
Auto-merging robots/pallet_mover.json
Merge made by the 'ort' strategy.
```

</details>

Open `robots/pallet_mover.json`. It's still on version 1.0.1, in km/h, and it now has `goods_in` and `packing` as
well, at 3.6 and 5.4 km/h. The operations lead wrote them as 1.0 and 1.5 m/s, for version 1.0.0, and Omni converted
them on the way in. The operations lead's change from part 7 (5.4 km/h in the aisles) is still there too.

> Omni lists the zones in alphabetical order (aisles, dispatch, goods_in, packing). The order doesn't change what
> the settings mean.

Without Omni, this merge would have gone quietly wrong. The operations lead only *added* lines, so git would have
merged them without complaint, putting their m/s speeds into your km/h file: a pallet mover limited to 1.0 and
1.5 km/h, below the 1.8 minimum and slow enough to block goods-in. Only validation would have caught it.

### 3. Check everything follows the rules

*Covered in: part 2.*

<details>
<summary>Show me how</summary>

```bash
omni validate
```

**AI assistant:**

> Validate the whole Omni package.

You should see **6 passed**.

</details>

### 4. What's changed since before peak?

Your section view from part 7, `generated/section.json`, shows the section before peak season. Compose a new
section view to `generated/section-peak.json`, then compare the two, showing only changes in meaning.

*Covered in: parts 6 and 7.*

<details>
<summary>Show me how</summary>

```bash
omni compose section.json --out generated/section-peak.json
omni diff --no-schematic generated/section.json generated/section-peak.json
```

**AI assistant:**

> Compose `section.json` to `generated/section-peak.json`. Then use Omni to compare `generated/section.json` with
> `generated/section-peak.json`, and just show me what changed in meaning.

</details>

You should find two changes in meaning:

- **Pallet Mover:** `goods_in` and `packing` have been added (Omni marks whole new sections with `^`). That's the
  operations lead's peak-season plan.
- **Picker:** the aisles' day speed starts at 05:30 instead of 06:00. That's your change from part 8.

Look at the speeds: the section view shows them in m/s, even though the picker and the pallet mover files are both
in km/h. The section view asks for every robot at version 1.0.0, so Omni converts them on the way in.

### 5. A peak-season view for the forklift team

Make a copy of the peak-season section view in km/h, as YAML, at `generated/section-peak-kmh.yaml`. When you're
done, make sure `section.json` still asks for every robot at version 1.0.0.

*Covered in: part 6, steps 4 and 5.*

> **Hint:** which version of the robot is in km/h?

<details>
<summary>Show me how</summary>

Change every `?at=1.0.0` in `section.json` to `?at=1.0.1`, then:

```bash
omni compose section.json --out generated/section-peak-kmh.yaml
```

Then change `section.json` back to `?at=1.0.0`.

**AI assistant:**

> Compose `section.json` with every robot at version 1.0.1, as YAML, and save it to
> `generated/section-peak-kmh.yaml`. Leave `section.json` as it is.

</details>

The picker's aisles should read `05:30: 3.6`.

## Checkpoint

Validate the package one last time: **6 passed**. Then save your work:

```bash
git add -A
git commit -m "Ready for peak season"
```

Compare with the solution if you like: `git diff part-9-solution`.

## What you've learned

Congratulations, you've finished the tutorial! Here's everything you used along the way:

| Idea | What it's for | Part |
|------|---------------|------|
| **Package** and **catalog** | Telling Omni which files to look after | 1 |
| **Schema** and **validation** | Describing what a correct file looks like, and catching mistakes | 2 |
| **Model** and **versions** | Rules that can change over time, with every version on record | 3 |
| **Migrations** | Recording each change to the rules, and how to carry files across it | 4 |
| **Versioning by migratability** | PATCH, MINOR or MAJOR, depending on whether files can move forward and back | 4 |
| **Migrating** | Moving files between versions, forwards or back | 5 |
| **References** and **composing** | Building one consistent view from many files, in any version, units or format | 6 |
| **Semantic diff** | Seeing what really changed, separate from how it's written | 7 |
| **Semantic merge** | Combining people's changes, even across versions | 8, 9 |

The big idea running through all of it: because a model records exactly how its rules change, Omni can move
settings between versions **without changing what they mean**. Changing the units of every setting doesn't have to
break anything, and files on different versions can still be compared, combined and merged.

## Where next?

- Run `omni example` in an empty folder to get Omni's own example package to explore.
- Try Omni on your own settings files: `omni init`, then `omni track` them.
- Find out more at [omni-clm.com](https://omni-clm.com/).
