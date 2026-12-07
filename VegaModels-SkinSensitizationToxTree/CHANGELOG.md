# Changelog

History of the Skin Sensitization classification model (Toxtree),
`InSilico:VegaModels-SkinSensitizationToxTree`. Each model module of this repository keeps its own changelog,
since each one carries its own version. The history starts with 1.0.2: the changes of the earlier versions were
not recorded.

## 1.0.2 - 2026-12-07

Built on InSilico Core 1.4.2, which carries CDK 2.14.1 instead of 2.3.

- **The pin on `beam-core` 1.3.3 is gone.** It was there because CDK 2.3 was built against that version, while
  LATEST resolved to 1.4, which no longer has `Graph.parse(String, boolean, Set)`. CDK 2.14.1 brings beam 1.4
  itself, so the module now takes beam transitively from the Core and `beam-core` and `beam-func` agree on 1.4
  again. The module declares no dependency of its own any more.
- **Fullerene C60 (CUR-366) is now classified** instead of failing: CDK 2.14.1 parses and normalizes it, where 2.3
  rejected it. It comes out as "SN2-Nucleophilic Aliphatic Substitution" with status `OK_AD_MISSING`. It is the
  only change on the regression dataset.
- Regression reference regenerated for that one molecule.
