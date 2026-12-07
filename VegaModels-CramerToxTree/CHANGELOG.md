# Changelog

History of the Cramer rules model (Toxtree), `InSilico:VegaModels-CramerToxTree`. Each model module of this
repository keeps its own changelog, since each one carries its own version. The history starts with 1.1.1: the
changes of the earlier versions were not recorded.

## 1.1.1 - 2026-12-07

Built on InSilico Core 1.4.2, which carries CDK 2.14.1 instead of 2.3, and on ToxTreeRules 1.0.1.

- **Fullerene C60 (CUR-366) is now classified** instead of failing: CDK 2.14.1 parses and normalizes it, where 2.3
  rejected it. It comes out as "High (Class III)" with status `OK_AD_MISSING`. It is the only change on the
  regression dataset: every other molecule keeps the class it had.
- Regression reference regenerated for that one molecule.
