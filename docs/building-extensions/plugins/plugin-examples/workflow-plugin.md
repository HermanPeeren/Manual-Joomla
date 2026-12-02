---
title: Workflow Plugin
sidebar_position: 9
---

Workflow Plugin
===============

## Introduction

When [workflows](../../../general-concepts/workflows.md) are switched on for a component, items move from stage to stage
through **transitions**. A workflow plugin adds **actions** to these transitions: when a transition is executed, the plugin
does something with the items, for example publish them, feature them or send a notification. Joomla comes with three
workflow plugins: *Workflow - Publishing*, *Workflow - Featuring* and *Workflow - Notification*.

This page describes how a workflow plugin works, and builds a small one: **Workflow - Access**, which sets the access
level of the items in a transition (for example: make an article *Registered* when it is published).

## How a workflow plugin works

A workflow plugin is a normal plugin in the `workflow` group. It uses the
`Joomla\CMS\Workflow\WorkflowPluginTrait` and listens to some of these events:

| Event | What a workflow plugin does with it |
|---|---|
| `onContentPrepareForm` | For the transition form (`com_workflow.transition`): add the plugin's action fields from `forms/action.xml`. For an item form: e.g. make a field read-only that the workflow manages. |
| `onWorkflowBeforeTransition` | Check whether the transition may be executed for these items; stop it with `$event->setStopTransition()`. |
| `onWorkflowAfterTransition` | Perform the action on the items. |
| `onWorkflowFunctionalityUsed` | Tell the component that the plugin manages a functionality, e.g. `core.state` (then the component disables its own state buttons). |
| `onContentBeforeSave`, `onContentBeforeChangeState`, ... | Refuse changes that the workflow manages, e.g. a changed state when the state is set by transitions. |
| `onBeforeBatch` | Guard what a workflow manages in a batch process, e.g. the category in a batch move. |

The settings of an action are stored in the transition's `options`. In the transition events,
`$event->getArgument('transition')->options` is a `Registry` with them.

### The trait

`WorkflowPluginTrait` gives a workflow plugin:

| Method | Use |
|---|---|
| `enhanceWorkflowTransitionForm($form, $data)` | Loads `forms/action.xml` into the transition form, if the plugin supports the workflow's component and works in that workflow. Returns the workflow, or `false`. |
| `isSupported($context)` | Override this: does the plugin work for this context (e.g. `com_content.article`)? |
| `checkAllowedAndForbiddenlist($context)` | The plugin parameters `allowedlist` and `forbiddenlist`: the components the plugin works for. |
| `checkExtensionSupport($context, $functionality)` | Workflows are active for the context, and the component supports the functionality (e.g. `core.state`). |
| `getWorkflow($workflowId)` | The workflow. |

### Included and excluded workflows

:::note[Joomla 6.3]
Available since Joomla 6.3.
:::

Without further settings, a workflow plugin works in every workflow of the components it supports. With the parameters
**Included Workflows** (`workflows_included`) and **Excluded Workflows** (`workflows_excluded`) a site administrator can
limit it to some workflows:

- both empty: all workflows (as before 6.3);
- included workflows set: only in those;
- excluded workflows: never in those.

A workflow cannot be in both lists: the form rule `Workflowlists` refuses that. Add the two fields to the plugin's manifest
(see the example below), with the form field `Workflows` and the rule `Workflowlists`.

The trait checks these parameters itself in `enhanceWorkflowTransitionForm()`: in other workflows, the plugin's actions
don't appear on the transitions. In its own event handlers, a plugin checks them with:

| Method | Use |
|---|---|
| `checkTransitionWorkflow($transition)` | In `onWorkflowBeforeTransition` / `onWorkflowAfterTransition`: does the plugin work in the transition's workflow? |
| `checkItemWorkflow($extension, $itemId, $categoryId = 0)` | In item events: does the plugin work in the item's workflow? A new item (ID 0) gets the workflow of its category. |
| `checkItemsWorkflow($extension, $itemIds)` | Does the plugin work in the workflow of at least one of these items? |
| `checkAllWorkflowsOfExtension($extension)` | Does the plugin work in all workflows of the component? E.g. before hiding toolbar buttons in a list view, for all items. |
| `checkFunctionalityUsedWorkflow($event)` | In `onWorkflowFunctionalityUsed`: does the plugin work in the workflow asked for? |
| `checkIncludedAndExcludedWorkflows($workflowId)` | The check itself, for a workflow ID. |
| `getWorkflowIdOfItem($extension, $itemId, $categoryId = 0)` | The workflow of an item. |

A component asks whether a workflow plugin manages a functionality in one workflow with
`isFunctionalityUsedInWorkflow($functionality, $extension, $workflowId)` (in `WorkflowServiceTrait`). The
`onWorkflowFunctionalityUsed` event then has the argument `workflowId`. `isFunctionalityUsed()` still asks for any workflow.

## Example: Workflow - Access

The plugin adds an **Access Level** action to transitions. When such a transition is executed, the items get that access
level. It works for every component with workflows whose items have an access level, and it has the four standard
parameters: allowed and forbidden components, included and excluded workflows.

The files:

```
plg_workflow_access/
  access.xml
  services/provider.php
  src/Extension/Access.php
  forms/action.xml
  language/en-GB/plg_workflow_access.ini
  language/en-GB/plg_workflow_access.sys.ini
```

### Manifest

The four parameters use the form fields `workflowcomponentsections` and `workflows`. Joomla's own language strings
(`JWORKFLOW_...`) give them their labels.

```xml title="plg_workflow_access/access.xml"
<?xml version="1.0" encoding="UTF-8"?>
<extension type="plugin" group="workflow" method="upgrade">
	<name>plg_workflow_access</name>
	<author>Joomla! Project</author>
	<creationDate>2026-12</creationDate>
	<version>1.0.0</version>
	<description>PLG_WORKFLOW_ACCESS_XML_DESCRIPTION</description>
	<namespace path="src">My\Plugin\Workflow\Access</namespace>
	<files>
		<folder plugin="access">services</folder>
		<folder>src</folder>
		<folder>forms</folder>
		<folder>language</folder>
	</files>
	<config>
		<fields name="params">
			<fieldset name="basic">
				<field
					name="allowedlist"
					type="workflowcomponentsections"
					label="JWORKFLOW_EXTENSION_ALLOWED_LABEL"
					description="JWORKFLOW_EXTENSION_ALLOWED_DESCRIPTION"
					multiple="multiple"
					layout="joomla.form.field.list-fancy-select"
				/>
				<field
					name="forbiddenlist"
					type="workflowcomponentsections"
					label="JWORKFLOW_EXTENSION_FORBIDDEN_LABEL"
					description="JWORKFLOW_EXTENSION_FORBIDDEN_DESCRIPTION"
					multiple="multiple"
					layout="joomla.form.field.list-fancy-select"
				/>
				<field
					name="workflows_included"
					type="workflows"
					label="JWORKFLOW_WORKFLOWS_INCLUDED_LABEL"
					description="JWORKFLOW_WORKFLOWS_INCLUDED_DESCRIPTION"
					multiple="multiple"
					layout="joomla.form.field.list-fancy-select"
					filter="intarray"
					validate="workflowlists"
				/>
				<field
					name="workflows_excluded"
					type="workflows"
					label="JWORKFLOW_WORKFLOWS_EXCLUDED_LABEL"
					description="JWORKFLOW_WORKFLOWS_EXCLUDED_DESCRIPTION"
					multiple="multiple"
					layout="joomla.form.field.list-fancy-select"
					filter="intarray"
					validate="workflowlists"
				/>
			</fieldset>
		</fields>
	</config>
</extension>
```

### Service provider

```php title="plg_workflow_access/services/provider.php"
<?php

\defined('_JEXEC') or die;

use Joomla\CMS\Extension\PluginInterface;
use Joomla\CMS\Factory;
use Joomla\CMS\Plugin\PluginHelper;
use Joomla\Database\DatabaseInterface;
use Joomla\DI\Container;
use Joomla\DI\ServiceProviderInterface;
use My\Plugin\Workflow\Access\Extension\Access;

return new class () implements ServiceProviderInterface {
    public function register(Container $container): void
    {
        $container->set(
            PluginInterface::class,
            $container->lazy(Access::class, function (Container $container) {
                $plugin = new Access((array) PluginHelper::getPlugin('workflow', 'access'));
                $plugin->setApplication(Factory::getApplication());
                $plugin->setDatabase($container->get(DatabaseInterface::class));

                return $plugin;
            })
        );
    }
};
```

### The action

The fields of `forms/action.xml` are in the group `options`: their values are stored in the transition's options.
Always give them a `filter`.

```xml title="plg_workflow_access/forms/action.xml"
<?xml version="1.0" encoding="UTF-8"?>
<form>
	<fields name="options">
		<fieldset name="access" label="PLG_WORKFLOW_ACCESS_TRANSITION_ACTIONS_LABEL">
			<field
				name="access"
				type="accesslevel"
				label="PLG_WORKFLOW_ACCESS_TRANSITION_ACTIONS_ACCESS_LABEL"
				filter="integer"
				>
				<option value="">PLG_WORKFLOW_ACCESS_DO_NOT_CHANGE</option>
			</field>
		</fieldset>
	</fields>
</form>
```

### The plugin class

- `onContentPrepareForm()` adds the action to the transition form through the trait.
  `enhanceWorkflowTransitionForm()` calls `isSupported()` and checks the included and excluded workflows.
- `onWorkflowAfterTransition()` does nothing unless the plugin supports the context and works in the transition's workflow.
  Then it sets the access level of the items.
- `isSupported()` accepts a context if it is allowed by the plugin parameters, workflows are active for it and its table
  has an access level.

```php title="plg_workflow_access/src/Extension/Access.php"
<?php

namespace My\Plugin\Workflow\Access\Extension;

use Joomla\CMS\Event\Model\PrepareFormEvent;
use Joomla\CMS\Event\Workflow\WorkflowTransitionEvent;
use Joomla\CMS\MVC\Factory\MVCFactoryServiceInterface;
use Joomla\CMS\Plugin\CMSPlugin;
use Joomla\CMS\Table\TableInterface;
use Joomla\CMS\Workflow\WorkflowPluginTrait;
use Joomla\CMS\Workflow\WorkflowServiceInterface;
use Joomla\Database\DatabaseAwareInterface;
use Joomla\Database\DatabaseAwareTrait;
use Joomla\Event\SubscriberInterface;
use Joomla\Utilities\ArrayHelper;

\defined('_JEXEC') or die;

/**
 * Workflow - Access: sets the access level of the items in a transition.
 */
final class Access extends CMSPlugin implements SubscriberInterface, DatabaseAwareInterface
{
    use DatabaseAwareTrait;
    use WorkflowPluginTrait;

    /**
     * Load the language file on instantiation.
     *
     * @var    boolean
     */
    protected $autoloadLanguage = true;

    /**
     * The events this plugin listens to.
     *
     * @return  array
     */
    public static function getSubscribedEvents(): array
    {
        return [
            'onContentPrepareForm'      => 'onContentPrepareForm',
            'onWorkflowAfterTransition' => 'onWorkflowAfterTransition',
        ];
    }

    /**
     * Add the action ("Access Level") to the transition form.
     *
     * @param   PrepareFormEvent  $event  The event
     *
     * @return  void
     */
    public function onContentPrepareForm(PrepareFormEvent $event): void
    {
        $form = $event->getForm();

        if ($form->getName() !== 'com_workflow.transition') {
            return;
        }

        // Loads forms/action.xml, but only for a workflow this plugin works in
        $this->enhanceWorkflowTransitionForm($form, $event->getData());
    }

    /**
     * Set the access level of the items that went through the transition.
     *
     * @param   WorkflowTransitionEvent  $event  The event
     *
     * @return  void
     */
    public function onWorkflowAfterTransition(WorkflowTransitionEvent $event): void
    {
        $context    = $event->getArgument('extension');
        $transition = $event->getArgument('transition');
        $pks        = ArrayHelper::toInteger($event->getArgument('pks'));

        // Not for this component, or not in this workflow ("Included / Excluded Workflows")
        if (!$this->isSupported($context) || !$this->checkTransitionWorkflow($transition)) {
            return;
        }

        $access = $transition->options->get('access');

        if (!is_numeric($access) || empty($pks)) {
            return;
        }

        $table  = $this->getTable($context);
        $db     = $this->getDatabase();
        $access = (int) $access;

        $query = $db->createQuery()
            ->update($db->quoteName($table->getTableName()))
            ->set($db->quoteName($table->getColumnAlias('access')) . ' = :access')
            ->whereIn($db->quoteName($table->getKeyName()), $pks)
            ->bind(':access', $access);

        $db->setQuery($query)->execute();
    }

    /**
     * The plugin works for components with workflows, of which the items have an access level.
     *
     * @param   string  $context  The context, e.g. "com_content.article"
     *
     * @return  boolean
     */
    protected function isSupported($context)
    {
        if (!$this->checkAllowedAndForbiddenlist($context) || \count(explode('.', $context)) < 2) {
            return false;
        }

        $component = $this->getApplication()->bootComponent(explode('.', $context)[0]);

        if (!$component instanceof WorkflowServiceInterface || !$component->isWorkflowActive($context)) {
            return false;
        }

        $table = $this->getTable($context);

        return $table instanceof TableInterface && $table->hasField('access');
    }

    /**
     * The table of the items of this context.
     *
     * @param   string  $context  The context, e.g. "com_content.article"
     *
     * @return  TableInterface|null
     */
    private function getTable(string $context): ?TableInterface
    {
        $component = $this->getApplication()->bootComponent(explode('.', $context)[0]);

        if (!$component instanceof MVCFactoryServiceInterface || !$component instanceof WorkflowServiceInterface) {
            return null;
        }

        $table = $component->getMVCFactory()->createTable($component->getModelName($context), 'Administrator');

        return $table instanceof TableInterface ? $table : null;
    }
}
```

### Language files

```ini title="plg_workflow_access/language/en-GB/plg_workflow_access.ini"
PLG_WORKFLOW_ACCESS="Workflow - Access"
PLG_WORKFLOW_ACCESS_DO_NOT_CHANGE="- Do not change -"
PLG_WORKFLOW_ACCESS_TRANSITION_ACTIONS_ACCESS_LABEL="Access Level"
PLG_WORKFLOW_ACCESS_TRANSITION_ACTIONS_LABEL="Access"
PLG_WORKFLOW_ACCESS_XML_DESCRIPTION="Sets the access level of items in a workflow transition."
```

```ini title="plg_workflow_access/language/en-GB/plg_workflow_access.sys.ini"
PLG_WORKFLOW_ACCESS="Workflow - Access"
PLG_WORKFLOW_ACCESS_XML_DESCRIPTION="Sets the access level of items in a workflow transition."
```

### Trying it

1. Zip the folder and install it, then enable **Workflow - Access** in the plugins.
2. Switch on workflows for articles (Articles: Options → Integration → Enable Workflow).
3. Edit a transition of a workflow: it has an **Access** tab. Choose an access level and save.
4. Execute the transition on an article: the article gets that access level.
5. Set **Included Workflows** of the plugin to another workflow: the Access tab disappears from the transitions of this
   workflow, and executing them no longer changes the access level.

## Guarding what the workflow manages

The Access plugin only acts in transitions: the access level can still be changed in the article form. A plugin that wants
the workflow to be the only way to change something also listens to the item events, as *Workflow - Publishing* does for
the state:

- in `onContentPrepareForm`, for an item form, it makes the field read-only (`checkItemWorkflow()` decides whether the
  item is in a workflow the plugin works in);
- in `onContentBeforeSave` it refuses a changed value;
- in `onBeforeBatch` it keeps the value in a batch process: the event's `src` is the table being changed, so the plugin can
  set the old value back. Since Joomla 6.3 the workflow plugins are loaded for a batch, and com_content triggers
  `onBeforeBatch` for a batch move.
