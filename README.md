# iLogic Rules: A Practical Automation Library for Autodesk Inventor

<!-- add image: ![Hero infographic](images/hero-infographic.png) -->
<!-- Hero poster: CHALLENGE / SOLUTION / IMPACT. Left: repetitive checks and lookups done by hand in Inventor. Centre: drop-in rules for part, assembly, drawing and validation work. Right: 11 rules implemented, 100-rule roadmap. -->

Every Inventor team has an unwritten list of chores. Check that the chamfers match the edge-break standard. Set the right K-factor before bending sheet metal. Type the mass into the iProperties. Look up the bolt torque. Decide whether each component is make or buy. Fill the title block. Export forty drawings to PDF with sensible names. Make sure nobody saved a part with material "Generic".

Each of these takes a minute or two. Across a project they add up to days, and because they're done by hand they're done inconsistently.

**iLogic Rules** is a library of self-contained automation rules for Autodesk Inventor that take these chores off the engineer's plate. Each one is a single drop-in rule with its settings at the top: edit the table, run it, done.

---

## The problem

iLogic is built into Inventor and is powerful, but most teams use it for one-off scripts that live on a single engineer's machine. Those scripts tend to share the same weaknesses:

- settings are hard-coded deep inside the logic, so adapting them to a new standard means editing code;
- units are assumed rather than converted (Inventor's internal length unit is centimetres, whatever the document shows);
- one read-only Content Center part makes the whole script fail;
- errors disappear silently instead of being logged.

The goal of this library is the opposite: rules that are easy to adopt, safe on real-world files, and built to a single, consistent standard.

## What the library does

Eleven rules are implemented across four areas, out of a 100-rule catalogue that serves as the roadmap.

**Part modelling**
- **Chamfer and fillet standards enforcer.** Scans every chamfer and fillet, reports sizes that aren't on the approved list, and can snap them to the nearest standard value.
- **Sheet metal K-factor auto-setter.** Sets the K-factor and minimum bend radius from a material and thickness lookup, before the first bend is placed.
- **Mass and centre-of-gravity reporter.** Writes mass, volume and CG to custom iProperties on save, and warns against a mass budget.

**Assembly**
- **Fastener torque populator.** Estimates tightening torque per bolt from size, property class and friction condition, and writes it to a property.
- **Make vs buy classifier.** Classifies every component as make or buy from Content Center membership, BOM structure and geometry, bottom-up through sub-assemblies.
- **Material assignment checker.** Finds parts left on a generic material or with none, and can assign a default.

**Drawing**
- **Title block auto-populator.** Copies iProperties from the referenced model into the drawing so the title block fills itself.
- **PDF batch publisher.** Publishes a whole folder of drawings to PDF, names each file from its iProperties, and writes a CSV index.

**Validation**
- **Parameter range validator.** Checks parameters against min/max limits and flags values that are out of range or close to a limit.
- **File naming convention enforcer.** Validates the filename against a pattern, explains *why* a name fails, and cross-checks the part number.
- **iProperties completeness checker.** Scores how complete the fields are that BOM export and title blocks depend on.

<!-- add image: ![Rule output example](images/screenshot-rule-report.png) -->
<!-- Screenshot: a rule's result dialog in Inventor, e.g. the chamfer/fillet enforcer listing non-standard sizes, or the iProperties completeness score. Generic demo part only. -->

## Key features

- **Self-contained.** No rule depends on another. Take one, or take all eleven.
- **Configuration first.** Each rule opens with a clearly marked settings block (approved sizes, lookup tables, limits, naming patterns). The defaults are illustrative, not anyone's house standard.
- **Explicit unit conversion** through Inventor's own units API, never assumed.
- **Read-only files are expected.** Content Center and other read-only parts are counted and reported instead of aborting the run.
- **Nothing destructive without asking.** The batch publisher confirms before writing. The naming enforcer deliberately refuses to rename files, because renaming a referenced file breaks every assembly that points at it.
- **Logged, not silent.** Every API call that can fail on real-world files is guarded, and failures go to the iLogic log.
- **Trigger-ready.** Several rules are designed to run automatically on events, for example before save or after opening a drawing, with quiet modes so they don't flood the user with dialogs.

## How it works

Every rule follows the same internal shape, which makes the library predictable to read, adopt and extend.

```mermaid
flowchart TD
    T["Trigger<br/>(manual run or iLogic event:<br/>before save, after open)"] --> C["Configuration block<br/>(team's own tables and limits)"]
    C --> G["Guard<br/>(right document type?<br/>read-only? Content Center?)"]
    G --> S["Scan<br/>(features, components,<br/>parameters, iProperties, files)"]
    S --> U["Convert units explicitly"]
    U --> E{"Evaluate against<br/>the configured standard"}
    E -- "report" --> R["Summary dialog<br/>+ iLogic log"]
    E -- "fix (where allowed,<br/>with confirmation)" --> W["Write values /<br/>properties / PDFs"]
    W --> R
```

<!-- add image: ![Rule anatomy infographic](images/rule-anatomy-infographic.png) -->
<!-- Infographic: anatomy of a rule as a vertical stack (configure -> guard -> scan -> evaluate -> report/fix), with the four implemented categories and their rule counts beside it. -->

The rules are grouped into folders by area, and Inventor searches sub-folders of its external rule directory, so the whole library can be pointed at directly without copying files around.

Some rules are only useful in context:

- The **torque rule** uses the standard short-form torque estimate with preload as a fixed fraction of proof load. It's a planning figure, not a joint calculation. Anything safety-critical needs VDI 2230 or an equivalent calculation, signed off by the design owner, and the rule header says so.
- The **K-factor rule** expects the sheet metal rule to use a K-factor unfold method, not a bend table, and its lookup table should be checked against your own bend tests.

## Tech stack

- Autodesk Inventor 2022 and later
- iLogic external rules (VB.NET, strict compilation settings)
- Inventor API: features, BOM, iProperties, units of measure, sheet metal styles, drawing export
- CSV output for the PDF publishing index

## Workflow walkthrough

1. **Point Inventor at the library.** In the iLogic configuration, add the folder as an external rule directory, or copy in only the rules you want.
2. **Configure.** Open a rule and edit the settings block at the top: your approved chamfer sizes, your material and thickness table, your naming pattern, your required iProperties.
3. **Run on demand.** Open a part, assembly or drawing, go to the External Rules tab of the iLogic browser, then right-click and choose Run Rule.
4. **Read the summary.** Each rule reports what it found, what it changed and what it skipped (for example read-only parts).
5. **Automate.** Attach the checks that suit it to event triggers: mass/CG, naming and iProperties before save, title block and K-factor after open.
6. **Troubleshoot from the log.** If a rule stops early, the iLogic log shows the reason.

<!-- add image: ![External rules browser](images/screenshot-external-rules.png) -->
<!-- Screenshot: Inventor's iLogic browser, External Rules tab, showing the library's folder tree (part-modeling / assembly / drawing / validation) with the rules listed. Crop out any user folder path. -->

## Results and impact

The repository makes no performance claims, so none are made here. What it does provide:

- **11 working rules** covering part modelling, assembly, drawing and validation.
- A **100-rule catalogue** across ten categories (part modelling, assembly, drawing, BOM/ERP, validation, manufacturing, pipe and frame, Excel/database, UI forms and AI-assisted), each with a stated problem and difficulty.
- A consistent engineering standard for how rules handle configuration, units, read-only files and errors, so new rules start from a solid base.

## Limitations and roadmap

- **Not yet commissioned on a live Inventor session.** The rules are written against the Inventor API and reviewed, but some object paths (fillet edge sets, sheet metal unfold method) change between releases. Treat them as reviewed code that still needs commissioning on your version.
- **Torque values are estimates.** They are for planning only and are no substitute for a joint calculation.
- **The torque rule finds fasteners by name.** It reads occurrence names with a size such as "M8", not thread features.
- **Variable-radius fillets** are skipped by design.
- **Roadmap.** The next rules are the remaining beginner-level ones, which give the best effort-to-payoff ratio: a material-driven parameter cascade, a thread and tap auto-configurator, a revision block updater, a structural cut-length calculator and a surface-treatment spec documenter. After that come the other categories, ending with the AI-assisted rules.

---

Source code is private. Interested in a demo or collaboration? Reach out via my portfolio: https://sagarshedage7.github.io
