---
sidebar_position: 1
---

New Features
============

:::tip[Developer Note]
Since this version of Joomla has not been released yet, this page can change anytime.
:::

All the new features that have been added to this version.
Any changes in best practice.

## Workflow plugins can be limited to some workflows

A workflow plugin worked in every workflow of the components it supports. Now it has two parameters, **Included
Workflows** and **Excluded Workflows**: with both empty it works in all workflows, as before; otherwise only in the
included workflows and never in the excluded ones. A workflow cannot be in both lists.

- **PR**: TODO
- **What changed**:
  - `WorkflowPluginTrait` checks the parameters `workflows_included` and `workflows_excluded`:
    `enhanceWorkflowTransitionForm()` only adds a plugin's actions to transitions of workflows it works in. New methods
    for the plugin's own events: `checkTransitionWorkflow()`, `checkItemWorkflow()`, `checkItemsWorkflow()`,
    `checkAllWorkflowsOfExtension()`, `checkFunctionalityUsedWorkflow()`, `checkIncludedAndExcludedWorkflows()` and
    `getWorkflowIdOfItem()`.
  - New form field `Workflows` (all workflows, with their component) and form rule `Workflowlists` (no workflow in both
    lists), for the plugin's manifest.
  - `WorkflowServiceTrait::isFunctionalityUsedInWorkflow($functionality, $extension, $workflowId)`: whether a workflow
    plugin manages a functionality (e.g. `core.state`) in one workflow. The event `onWorkflowFunctionalityUsed` gets the
    argument `workflowId`.
  - `Workflow::getWorkflowIdByCategory($catId)`: the workflow new items in a category get.
  - The core plugins Workflow - Publishing, Featuring and Notification have the two parameters. Publishing and Featuring
    only lock the state and featured fields of items in workflows they work in; the article list follows the workflow
    of each article.
  - Batch processing: models with workflows load the workflow plugins before a batch
    (`WorkflowBehaviorTrait::workflowBeforeBatch()`), and com_content's batch move triggers `onBeforeBatch`, as
    `AdminModel::batchMove()` does. A workflow plugin can now guard what the workflow manages in a batch move.
- **Backward compatibility**: existing plugins and sites keep working as they did: without the parameters a plugin works in
  all workflows. To support the parameters, a third-party workflow plugin adds the two fields to its manifest and calls
  `checkTransitionWorkflow()` (and for item events `checkItemWorkflow()`) in its own event handlers.
- **Documentation**: [Workflow Plugin](/docs/building-extensions/plugins/plugin-examples/workflow-plugin), with an
  example plugin.
