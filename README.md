# ![Stratified generation](docs/strat.png)

I've been using this to work through design ideas with an LLM.

One of the problems I've had with asking for variations on something is that I can get quite a few of them without getting much variety.

## An example

Suppose I'm trying to name a tool that keeps a history of changes to a file.

| What the name refers to | Examples |
| --- | --- |
| When something happened | Then, Since, Once |
| A physical copy | Carbon Paper, Imprint |
| Something I can do | Undo That, Take Me Back |

If I pick *Carbon Paper*, what exactly did I like about it? The idea of making a copy? The reference to a physical object?

I'd try *Duplicate* and *Tracing Paper* next. One keeps the meaning and drops the imagery. The other keeps the paper and changes how the copy gets made.

[The worked example](references/patterns-and-evidence.md#round-by-round-example) goes through a few rounds of this.

## Try it

> Give me a few substantially different ways to approach this. Show me two examples of each. Pick your favorite and tell me why you'd choose it over the next best option.

[Read the skill](SKILL.md) · [Worked examples and evidence](references/patterns-and-evidence.md)

## Use the skill

Open [SKILL.md](SKILL.md) to read the instructions. To install it in a project that supports the Agent Skills format, run this from the project root.

```sh
mkdir -p .agents/skills
git clone https://github.com/jeremysball/stratified-generation.git .agents/skills/stratified-generation
```

[MIT license](LICENSE.md)
