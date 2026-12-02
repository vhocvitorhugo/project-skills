# Conteúdo modularizado

  root: "Canvas",
  formats,
  fields: {
    headline: prop.text({ label: "Headline", required: true, maxLength: 40 }),
    launchDate: prop.date({ label: "Launch date", required: true }),
    artwork: field.image({ label: "Artwork", required: true, fit: "cover", minWidth: 600, minHeight: 1080, accepts: ["png", "jpeg"] }),
  },
  rules: { require: { core: ["layout/overflow", "canvas/overflow", "image/overflow", "image/fit"] } },
  example: {
    headline: "Meet Orbit",
    launchDate: "2026-12-03",
    artwork: { src: "assets/example-artwork.png", width: 600, height: 1080 },
  },
  render(v, { format }) {
    const { width, height } = formats[format];
    return (
      <Canvas
        width={width}
        height={height}
        lang="en"
        fonts={[
          { family: "Inter", src: "/fonts/Inter-Regular.ttf", format: "truetype", weight: 400 },
          { family: "Inter", src: "/fonts/Inter-Bold.ttf", format: "truetype", weight: 700 },
        ]}
        style={{ backgroundColor: "#0b1020", color: "#ffffff", fontFamily: "Inter" }}
      >
        <Row style={{ height }}>
          <Column style={{ width: width / 2, height, padding: 64, justifyContent: "space-between" }}>
            <Column style={{ gap: 24 }}>
              <Heading level={1} field="headline" fit={{ sizes: [80, 64, 56], maxLines: 3 }} style={{ fontWeight: 700, lineHeight: 1.1 }}>
                {v.headline}
              </Heading>
              <Text field="launchDate" style={{ fontSize: 30 }}>{formatDate(v.launchDate, "en-US", { dateStyle: "long" })}</Text>
            </Column>
            <Text style={{ fontSize: 40, fontWeight: 700 }}>Orbit</Text>
          </Column>
          <Layer style={{ width: width / 2, height }}>
            <Image field="artwork" src={v.artwork} alt="" />
          </Layer>
        </Row>
      </Canvas>
    );
  },
});
```

```text
User request: "Make the Orbit 2 launch graphic for December 10, with this artwork."
Commands: design new templates/launch-graphic.tsx -o designs/orbit-2.values.json --set "headline=Orbit 2 is here"
  --set launchDate=2026-12-10 --set artwork=@art/orbit-2.png, then check and render on the values file
Observed (same versions, with satori 0.33.5 and @resvg/resvg-js 2.6.2): check exited 0 in both formats, and render
wrote out/designs/orbit-2.square.png (1080x1080) and orbit-2.landscape.png (1200x628). A 300x300 artwork was refused
with template/asset-pixels, and a one-word 40-character headline too wide for its half was caught by image/fit
("no size fits").
```

## Limitations

- Rules over which hosts a template's images load from (`images.domains`) come after `@hyper-elements/react` 0.5.2. With 0.5.2, choose the images' hosts in the template's fixed parts, and review images given as values.
- Lint's rules (`unsubscribe`, `link-text`, `lang`, `contrast`) apply to an Email or a Page. For an image, choose the colors in the template and note the contrast in its `description`.
- `check` enforces the rules the template declares. Compare `describe --json` with the brief to confirm each rule the brief asks for is there.
- `review` items, such as tone and guidance, are for a person to judge alongside `check`.
- A Canvas needs the two image engines and font files; a template that names remote fonts or images fetches them when it renders.
- On a Canvas, text is measured through its `fit`: give every Heading or Text that shows a field one, as in the Canvas example, and look at the rendered PNG before reporting it.
- To see how its emails render in Outlook, Gmail and other clients, use `email-testing`.

## Safety and side effects

- The install downloads packages from npm. The commands pin each one. After the install, the CLI runs from the project's own `node_modules`.
- A TSX design or template is code: the CLI runs it to render. Read a template or design from someone else before running `check` or `render` on it. A values file holds no JSX, but it names a template module, which runs. Because rendering executes authored code and writes design and output files, this skill is classified `critical` rather than read-only.
- `check` writes no output files (it may cache fetched fonts and images). `render` writes under `out/`, `design new` and `design set` write the values file they're given, and `template extract` writes the `-o` file (it refuses to replace one without `--force`). Writing the trusted-template list edits `package.json`.
- Rendering a Canvas or a Document loads the fonts and images the design names; http(s) ones are fetched once and cached. `--offline` fetches nothing, and a URL not in the cache then fails.
- Never edit a template to make a design pass; report the refusal instead.
- No account, credentials or cost.

## Sources and related skills

- Adapted from `skills/brand-templates/SKILL.md` and `example.tsx` in [hyper-elements/hyper-elements](https://github.com/hyper-elements/hyper-elements) at commit `e56a41d63b91b315049d138a573aeef2f79749cd`, the `@hyper-elements/react` 0.5.2 release (MIT, LICENSE retained in this folder). Changes: reorganised into this repository's template; `example.tsx` inlined as the first example, and a Canvas template example added; prerequisites, pinned installs, the Canvas engines and the lint-on-Canvas limit added; diagnostic fields, render outputs and the values-file behaviour checked against the CLI; limitations and side effects added.
- Documentation: https://hyperelements.dev/docs/templates
- Related: `email-testing`, `brand-guidelines`, `canva-automation`, `design-system`.
