# rulesets

This repository holds the Openflow rulesets, traffic traces and pipeline configurations that [Sable](https://github.com/Sable-Incremental-Cache-Eviction/sable) runs on. Sable includes it as a git submodule at `sable/rulesets`, and Sable's dataset generators write their output into it.

```
rulesets/
├── configs/                        # One YAML configuration per pipeline
├── gigaflow/                       # Source rulesets and traffic traces (Gigaflow, ASPLOS '25)
├── updates/                        # Written by Sable: base and update rulesets per update pattern (gitignored)
├── generated/                      # Written by Sable: per-table CSVs and traffic per update pattern (gitignored)
└── README.md, LICENSE
```

## Source rulesets

`gigaflow/low-locality/` contains the low-locality rulesets of the five pipelines from the Gigaflow paper ("Gigaflow: Pipeline-Aware Sub-Traversal Caching for Modern SmartNICs", ASPLOS'25). PipeBench generated them; they were then installed in Open vSwitch and dumped again, so `clean_ruleset.ovs` is exactly what OVS works with.

| Directory | Pipeline |
|---|---|
| `gigaflow/low-locality/pisces/l2l3-acl/of2/10k/` | PISCES L2/L3 + ACL |
| `gigaflow/low-locality/cord/ofdpa/of2/10k/` | CORD OF-DPA |
| `gigaflow/low-locality/openflow-ttp/l2l3-acl/of2/10k/` | Openflow TTP L2/L3 + ACL |
| `gigaflow/low-locality/antrea/ovs/of2/10k/` | Antrea |
| `gigaflow/low-locality/ovn/logical-switch/of2/10k/` | OVN logical switch |

Each directory has four files:

| File | Contents |
|---|---|
| `clean_ruleset.ovs` | the ruleset as OVS installs it; Sable reads this one |
| `ruleset.ovs` | the ruleset as PipeBench generated it, before the OVS round trip |
| `ruleset.traffic` | a matching traffic trace of 100,000 packets |
| `rule_logs.txt` | PipeBench's log from generating the ruleset |

## Pipeline configurations

Each file in `configs/` describes one pipeline. The file name, without `.yml`, is the `config` value of every Sable command.

| `config` | Tables | Update patterns |
|---|---|---|
| `pisces-l2l3-acl` | 7 | 11 |
| `cord-ofdpa` | 10 | 11 |
| `openflow-ttp-l2l3-acl` | 8 | 11 |
| `antrea-ovs` | 22 | 11 |
| `ovn-logical-switch` | 30 | 16 |

A configuration has these sections:

- **`tables`**: for each table, its name and the header fields it matches (`fields`), with fixed values (`values`) or prefix lengths (`masks`) where a field takes only those.
- **`traversals`** and **`dag_adjacency`**: the paths packets take through the tables and the graph of tables they form. The circuit generator builds the circuit from them, and `make show-pipeline` draws the graph.
- **`update_strategies`**: for each table that can receive updates, how its rules forward packets. `resubmit_to` names the table its rules resubmit to and whether all of them do (`always`); `output_to` does the same for an output port; `prefixes_covered_by_fallback` lists prefix lengths that shorter prefixes cover. The update patterns' strategies use these entries to pick eligible rules.
- **`update_patterns`**: the experiments. Each pattern names a table, a `strategy` and a `size` (how many rules to update).
- **`params`**: the random seed, the source ruleset directory and file names, and where the generated files go. `max_tables_to_update` is not read by the current tools.

A pattern's `strategy` decides which rules of its table are eligible as updates:

| `strategy` | Eligible rules |
|---|---|
| `resubmit_always` | every rule except the `priority=0` default; requires `resubmit_to.always: true` |
| `resubmit_possible` | the rules that resubmit to `resubmit_to.table`, except the default; requires `resubmit_to.always: false` |
| `output_always` | the rules that output to `output_to.port`, except the default; requires `output_to.always: true` |
| `prefix_fallback` | the rules with a prefix match, when `prefixes_covered_by_fallback` is not empty |

The update patterns are the same in every configuration: the end-to-end evaluation (`security`, `pruning`, `recovery`, `elasticity`, `telemetry`), the update-size benchmark (`benchmark_2percent` … `benchmark_10percent`) and the cache-size benchmark (`benchmark_cache_size_50K`, which uses 50,000 packets of traffic instead of 100,000). `ovn-logical-switch` also has the traversal benchmark (`benchmark_skipped_tables_0`, `_1`, `_2`, `_3` and `_5`), which applies updates at different tables.

## How Sable uses this repository

All paths in the configurations are relative to the root of the Sable repository (for example `rulesets/gigaflow/...`), so this repository must be checked out at `sable/rulesets`. Sable's README covers the commands; this is what each step reads and writes here:

1. `make generate-pipebench-updates-for-sable config=<config>` reads `configs/<config>.yml` and the source `clean_ruleset.ovs`. For every update pattern it picks `size` eligible rules from the pattern's table and writes `updates/<pipeline>/<pattern>/base_ruleset.ovs` (everything else), `add_ruleset.ovs` (the picked rules) and `delete_ruleset.ovs` (the same rules without actions).
2. `make generate-pipebench-pipeline-for-sable config=<config>` converts those rulesets into `generated/<pipeline>/<pattern>/base_ruleset/` and `add_ruleset/`: one CSV per table and wildcard combination (`t<table>_wc<n>.csv`) and `per_table_wcs.csv`, which lists the combinations. It also converts `ruleset.traffic` into `generated/<pipeline>/<pattern>/traffic.csv`.
3. Sable's circuit generator reads the configuration and `per_table_wcs.csv` to decide the shape of each circuit, and the compiled binaries read the configuration and the CSVs in `generated/` when they run.

Every random choice (which rules become updates, rule IDs, packet IDs) comes from the configuration's `params.seed`, and the generators process the patterns in the order they appear in `update_patterns`. Regenerating therefore gives the same files on any machine. Reordering, adding, removing or resizing a pattern changes the data of every pattern after it, so add new patterns at the end of the list.

`.gitignore` excludes the contents of `updates/` and `generated/`, so the files Sable generates never show up as changes in this repository.

## Adding a pipeline or an update pattern

- **A pattern:** append it to `update_patterns` with a `size`, a `strategy` and a `table` that has an entry in `update_strategies`.
- **A pipeline:** add its source files under `gigaflow/` (or a new directory) and a configuration in `configs/` that points at them in `params.openflow_ruleset.path`.

Then, in Sable, regenerate the datasets and the circuit code for that configuration. Sable's `*-all-configs` and `run-all-sable-experiments` targets list the pipelines and patterns explicitly in its Makefile; add the new ones there to include them.

## Reference

Please cite this paper when using Sable:

```bibtex
@inproceedings{zulfiqar2027sable,
    title = {{Incremental Cache Eviction for Modern vSwitches}},
    author = {Zulfiqar, Annus and Pfaff, Ben and Antichi, Gianni and Shahbaz, Muhammad},
    booktitle = {USENIX NSDI},
    year = {2027},
}
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE). The source rulesets in `gigaflow/` come from the Gigaflow paper's PipeBench rulesets; cite that paper when you use them.
