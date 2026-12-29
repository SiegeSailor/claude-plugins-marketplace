# Flowcharts in Skills

Part of `harnesses:creating-skill`, for when a flowchart earns its place in a skill and how to render one.

## Choosing a Flowchart

Use a flowchart only for a non-obvious decision point, a process loop where you might stop too early, or a "when to use A vs B" decision:

```dot
digraph when_flowchart {
    "Need to show information?" [shape=diamond];
    "Decision where I might go wrong?" [shape=diamond];
    "Use markdown" [shape=box];
    "Small inline flowchart" [shape=box];

    "Need to show information?" -> "Decision where I might go wrong?" [label="yes"];
    "Decision where I might go wrong?" -> "Small inline flowchart" [label="yes"];
    "Decision where I might go wrong?" -> "Use markdown" [label="no"];
}
```

Everything else reads better in plain Markdown, and no flowchart uses labels without semantic meaning, such as `step1` or `helper2`:

| Content             | Use Instead     |
| ------------------- | --------------- |
| Code examples       | Markdown blocks |
| Linear instructions | Numbered lists  |
| Reference material  | Tables, lists   |

[`graphviz-conventions.dot`](graphviz-conventions.dot) in this directory holds the graphviz style rules.

## Rendering Flowcharts

To show a skill's flowcharts to your human partner, render them to SVG with [`render-graphs.js`](../scripts/render-graphs.js) from the `creating-skill` folder:

```shell
node scripts/render-graphs.js ../some-skill           # Each diagram separately
node scripts/render-graphs.js ../some-skill --combine # All diagrams in one SVG
```
