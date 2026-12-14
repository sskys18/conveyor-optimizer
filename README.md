# Conveyor Glass Layout Optimizer

A Python tool that searches for low-waste arrangements of glass panels across a conveyor width. It offers a command-line interface for CSV input and a Streamlit interface for entering panel types manually.

## Input data

The command-line tool reads a CSV with the exact column names `name`, `width_mm`, and `height_mm`. Dimensions are integer millimeters. The repository's `glass.csv` is a sample input.

```csv
name,width_mm,height_mm
Panel A,1000,800
Panel B,1200,600
```

Each row defines one glass type. The optimizer considers the original orientation and a 90-degree rotation when width and height differ. The input has no inventory or quantity column, so available stock is not constrained by this file. Use distinct, simple names because JSON output filenames are derived from the glass type name.

## Install

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The dependencies are PyYAML for CLI configuration and Streamlit for the interactive app.

## Command line

Run commands from the repository root. `--config` is a top-level option and should appear before the subcommand. It defaults to `config.yml`; command-line options override corresponding values from that YAML file.

### Case 1: fixed conveyor width

For each glass type in turn, require at least one panel of that type in the layout and return up to the requested number of near-optimal arrangements:

```bash
python -m conveyor_opt case1 --input glass.csv --output output
python -m conveyor_opt --config config.yml case1 --input glass.csv --output output --W 5600 --top-n 5
```

Options include `--W` for conveyor width in millimeters, `--top-n` for results per required type, `--delta` for the width tolerance around the best-used width, and `--dp-k` for the maximum layouts retained per dynamic-programming cell.

### Case 2: choose a conveyor width

Evaluate each integer width in the configured range, select the width with the lowest average waste ratio across the required types, then extract layouts at that width. Ties select the smaller width.

```bash
python -m conveyor_opt case2 --input glass.csv --output output
python -m conveyor_opt --config config.yml case2 --input glass.csv --output output --W-min 5200 --W-max 5600
```

Case 2 accepts `--W-min`, `--W-max`, `--top-n`, `--delta`, and `--dp-k`.

The default `config.yml` values are:

| Key | Default | Meaning |
| --- | ---: | --- |
| `W` | `5500` | Fixed width for case 1, in mm. |
| `W_min` | `5200` | First width evaluated in case 2, in mm. |
| `W_max` | `5500` | Last width evaluated in case 2, in mm. |
| `top_n` | `10` | Maximum layouts returned per required type. |
| `delta` | `5` | Used-width range, in mm, below the best feasible used width from which layouts may be selected. |
| `dp_k` | `20` | Maximum layouts kept in each dynamic-programming cell. |

## Output files

The CLI creates the output directory if needed. Both cases write:

- `mandatory_<name>.json`: ranked layouts for each glass type treated as the required type. Each file includes the type dimensions, selected conveyor width, used width, waste, panel counts, and orientations.
- `summary.csv`: one row per required type with its best used width, waste, panel count, and number of layouts found.
- `details.csv`: one row per returned layout, including its rank, width, waste, panel count, distinct type count, and a readable layout description. `R` marks a rotated panel in the description.

Case 2 also writes `score_by_W.csv`, with one row per candidate width and its average waste ratio. The CLI prints a short best-layout summary after exporting the files.

## Interactive app

Start the Streamlit app from the repository root:

```bash
streamlit run conveyor_opt/app.py
```

Add glass types by entering a name and dimensions, choose fixed-width or variable-width optimization, and run the optimizer. The interface shows a summary and diagrams for the returned layouts. It also supports an optional maximum perpendicular height `H`; entering `0` means no height limit. The CLI does not currently expose an `H` option. App results remain in the Streamlit session and are not exported to files.
