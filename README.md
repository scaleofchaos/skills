<p align="center">
  <a href="https://scaleofchaos.com#gh-dark-mode-only">
    <img
      src="https://raw.githubusercontent.com/scaleofchaos/brand/main/wordmark-dark.svg"
      alt="SCALE OF ChAOS"
      width="520"
    />
  </a>
  <a href="https://scaleofchaos.com#gh-light-mode-only">
    <img
      src="https://raw.githubusercontent.com/scaleofchaos/brand/main/wordmark-light.svg"
      alt="SCALE OF ChAOS"
      width="520"
    />
  </a>
</p>

<p align="center">
  Agent skills for reviewing distributed system designs
</p>

<p align="center">
  <a href="https://scaleofchaos.com">scaleofchaos.com</a>
  ·
  <a href="https://scaleofchaos.com/agents/">Install &amp; use</a>
  ·
  <a href="https://scaleofchaos.com/releases/">Release notes</a>
</p>

SCALE OF ChAOS is a practical framework for reviewing cloud and distributed application architectures: eleven lenses (State through Security) for finding what a design puts at risk, early enough to decide what to do about it.

The [site](https://scaleofchaos.com) is the source of truth for the framework, the review process, and how to run a review with an AI agent.

## What's in this repo

- `skills/scale-of-chaos-review/`: installable agent skill (`npx skills add`)
- `scale-of-chaos.md`: single-file guide for assistants without skills support
- [Releases](https://github.com/scaleofchaos/skills/releases): versioned zip and single-file downloads

These files are generated from [scaleofchaos.com](https://scaleofchaos.com). Prefer the site for setup, docs, and what's new.

## Install

```bash
npx skills add scaleofchaos/skills
```

Then open a chat with your design material and say:

```text
Run a SCALE OF ChAOS review with me.
```

Chat uploads, other agents, and more detail: [scaleofchaos.com/agents/](https://scaleofchaos.com/agents/).

Inspect this skill before you install it. Only install agent skills you trust.

## License

SCALE OF ChAOS by Richard Peterson is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The SCALE OF ChAOS name and logo are trademarks and are not covered by the license. Terms: [scaleofchaos.com/license/](https://scaleofchaos.com/license/).
