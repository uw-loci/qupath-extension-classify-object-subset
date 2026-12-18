# Classify Object Subset developer glossary

One name per concept in new code, comments and docs. The project-wide rules are in
`agents/extension-team/shared/NAMING_AND_CONCEPTS.md` (QPSC monorepo); this file adds the terms
specific to this extension and lists the names that must not change. Everything below was read
from the code; when the code changes, change this file in the same commit.

## Terms

| Concept | Use | Where |
|---|---|---|
| Subset | the objects a run applies the classifier to, chosen from the compatible objects of the image | `core/ObjectSubsetSelector` |
| Source mode | how the subset is chosen: all compatible objects, the selected objects, or a custom filter | `core/ObjectSourceMode` |
| Criteria | the immutable description of one run's subset and options | `core/SubsetCriteria` |
| Class filter | the set of classes an object may have to be included; "unclassified" is its own entry | `core/ClassFilter` |
| Measurement filter | one comparison on one measurement; several are combined with AND | `core/MeasurementFilter`, `core/Comparator` |
| Runner | executes one run from criteria with no UI; the dialog and the recorded script both call it | `core/SubsetClassificationRunner` |
| Preserve class | leave the existing class of an object untouched (`resetExistingClass=false`) | `scripting/ClassifySubsetScripts` |

## Never change

Contracts with workflow steps already recorded in users' images and with scripts built from
them. Add to them; do not rename or remove.

- **Scripting API** in `scripting/ClassifySubsetScripts`:
  `runClassifySubset(String classifierName, Map<String, ?> opts)` and
  `parseCriteria(Map<String, ?> opts)`, and the class's package
  `qupath.ext.classifyobjectsubset.scripting`, which recorded scripts import.
- **Option keys of that map**: `source`, `classes`, `includeDerived`, `measurement`, `op`,
  `value1`, `value2`, `measurements`, `preserveClass`.
- **Option values**: the `ObjectSourceMode` names `ALL_COMPATIBLE`, `SELECTED_ONLY`, `CUSTOM`;
  the `Comparator` names `LT`, `LE`, `GT`, `GE`, `EQ`, `NE`, `BETWEEN`; and the literal
  `(unclassified)` (`ClassFilter.UNCLASSIFIED_LITERAL`).
- **Workflow step name** `Apply classify object subset` (`WorkflowScriptBuilder.STEP_NAME`) and
  the shape of the script it records.
- **Window title** `Classify Object Subset` (key `dialog.title` in `strings.properties`): saved
  window positions are keyed on the title.

The extension has no preference keys of its own.
