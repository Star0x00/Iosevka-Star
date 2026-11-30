# Iosevka Star

Build plan + GitHub Actions build for a custom Iosevka
(`ss08` variants, fixed spacing, Regular/Bold, Upright/Italic).

## Layout

```
plans/Iosevka-Star-Fixed.toml   # base build plan
plans/<anything>.toml           # one file = one extra variant
.github/workflows/build.yml     # builds every plan in plans/
```

## Adding a variant

Drop a TOML file into `plans/`. It must contain at least one
`[buildPlans.<Name>]` table with a `family`; each such table is built
separately. Easiest: copy the base file and edit the plan name + `family`
(plan names must be unique, otherwise the concatenated TOML is invalid and the
job fails at the "Collect build plans" step).

```sh
cp plans/Iosevka-Star-Fixed.toml plans/Iosevka-Star-Ligatures.toml
# then edit: [buildPlans.Iosevka-Star-Ligatures], family = "Iosevka Star Ligatures"
```

The base plan is not special — it is just the first file in the directory.

## CI behaviour

1. Checkout `be5invis/Iosevka` `v34.9.1` into `iosevka/`.
2. `cat plans/*.toml > iosevka/private-build-plans.toml`, then parse it with
   `@iarna/toml` to list the plan names (validates TOML, requires `family`).
3. For each plan: `npm run build -- ttf::<plan>` (hinted TTF, `ttfautohint`).
4. Upload the whole `iosevka/dist` as artifact `iosevka-fonts`.
5. On a `v*` tag: one zip per plan, attached to the GitHub release.

Triggers: push to `main`, `v*` tags, `workflow_dispatch`.

## Local build

```sh
git clone --depth 1 --branch v34.9.1 https://github.com/be5invis/Iosevka
cp plans/*.toml Iosevka/private-build-plans.toml   # note: cat if >1 file
cd Iosevka && npm ci
npm run build -- ttf::Iosevka-Star-Fixed
```

## Notes

- `spacing = "fixed"` implies `fontconfig-mono` metrics with ligations
  disabled; use `spacing = "normal"` if you want ligatures.
