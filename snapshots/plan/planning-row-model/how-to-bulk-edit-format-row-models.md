---
title: "Configure bulk edit and formatting for row models in Fabric Plan"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/planning-row-model/how-to-bulk-edit-format-row-models](https://learn.microsoft.com/en-us/fabric/iq/plan/planning-row-model/how-to-bulk-edit-format-row-models) · Last updated on **2026-12-29**

<!-- /meta -->
Documentation index: https://learn.microsoft.com/llms.txt

Table of contents 

Exit editor mode

---

Note

Access to this page requires authorization. You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Configure bulk edit and formatting for row models in Fabric Plan

Summarize this article for me

Use Bulk Edit in a row model to update the configuration of multiple nodes at the same time. You can configure node types separately for closed and open periods, control whether selected nodes contribute to parent totals, and apply consistent number formatting and simulation settings.

Bulk Edit is useful when several nodes need the same configuration. Instead of editing each node individually, select the required nodes, configure the settings once, and apply the changes to the selection.

## Open a row model and select nodes

1. In the planning item, select the **Model** tab.
2. Select **Row Model**.

   [![Screenshot of the Model tab with Row Model selected.](../media/planning-row-model/how-to-bulk-edit-format-row-models/select-row-model-from-model-tab.png)](../media/planning-row-model/how-to-bulk-edit-format-row-models/select-row-model-from-model-tab.png#lightbox)
3. In the row model, select the checkboxes beside the nodes that you want to update. You can select multiple nodes.
4. On the ribbon, select **Bulk Edit** in the **Tools** group.

   [![Screenshot of two row model nodes selected and the Bulk Edit command on the ribbon.](../media/planning-row-model/how-to-bulk-edit-format-row-models/select-multiple-rows-and-open-bulk-edit.png)](../media/planning-row-model/how-to-bulk-edit-format-row-models/select-multiple-rows-and-open-bulk-edit.png#lightbox)

The Bulk Edit pane opens. It contains separate configuration sections for **Closed Period** and **Open Period**. The settings you configure under **Closed Period** apply to the selected nodes in closed periods. Settings under **Open Period** apply to the selected nodes in open periods.

The pane displays a notice that the configured values will replace the corresponding values in all selected rows. Review the selected nodes before you apply changes.

## Configure the selected nodes

Under **Configure as**, select the node type to assign to the selected nodes. The available options are:

- **Aggregate**
- **Data Source**
- **Formula**
- **Data Input**
- **Linked Row**

[![Screenshot of the Bulk Edit pane with the Configure as list open.](../media/planning-row-model/how-to-bulk-edit-format-row-models/configure-selected-row-model-nodes.png)](../media/planning-row-model/how-to-bulk-edit-format-row-models/configure-selected-row-model-nodes.png#lightbox)

The selected node type determines the configuration options that are available for the selected nodes:

- **Aggregate**: Configure how child nodes are aggregated. Available methods include Sum, Subtract, Product, Divide, Maximum, Minimum, First, Last, Average, Average (Leaf Only), and None.
- **Data Source**: Select the source field for the node.
- **Formula**: Enter a formula and insert row references.
- **Data Input**: Configure the default value as Static, Row, or Formula, depending on the required input.
- **Linked Row**: Select the row that the node references for the applicable period.

The row picker groups nodes by their parent to help you locate a reference. It excludes the nodes in the current selection so that a node can't reference itself.

**Driver Input** and **Distribution** aren't available in the bulk node type list. Configure those node types individually.

### Configure closed and open periods

Configure the two periods independently:

- Use **Closed Period** to configure nodes for closed periods.
- Use **Open Period** to configure nodes for open periods.

You can configure one period or both periods in the same **Bulk Edit** operation. For a period that you don't want to change, leave its **Configure as** option at **Select Configuration**. Only the settings that you change are applied; other settings remain unchanged.

Note

If neither period is configured, use **Closed Period** to make the initial configuration changes. The **Closed Period** configuration is used by default, and changes made there are reflected in the planning sheet. Configure **Open Period** separately when you need different settings for open periods.

For example, configure the selected nodes as **Data Source** for closed periods and leave open periods unchanged. You can then apply a different configuration to open periods in a separate operation.

### Set a data input value

To assign a data input value to the selected nodes:

1. Under the required period, select **Data Input** from **Configure as**.
2. Under **Default Value**, select the applicable option. The example in this procedure uses **Static**.
3. In **Value**, enter the value to assign. For example, enter `700000`.
4. Configure any additional settings that you want to apply.
5. Select **Apply**.

### Include a node in its parent total

Use **Include in total** to determine whether the selected nodes contribute to their parent node's total.

- Select **Include in total** when the selected nodes should contribute to the parent total.
- Clear **Include in total** when the selected nodes should not contribute to the parent total.

For example, you can clear this option for a percentage or reference row that should be displayed but excluded from the parent's aggregation. This prevents the row from being counted as part of the parent total.

### Configure number formatting

Use the formatting settings to control how values for the selected nodes appear in the planning sheet.

| Setting | Available values | Description |
| --- | --- | --- |
| **Scale** | None, Auto, Thousands, Millions, Billions, or Trillions | Changes the scale used to display the value. |
| **Decimal Points** | 0 through 8 | Sets the number of digits displayed after the decimal point. |
| **Prefix** | Text | Adds text before the displayed value, such as a currency symbol. |
| **Suffix** | Text | Adds text after the displayed value, such as K or M. |
| **Display as %** | On or Off | Displays the value as a percentage. |

To display a currency symbol:

1. Select the checkbox beside **Prefix**.
2. Enter the currency symbol, such as $.
3. If required, configure **Scale** and **Decimal Points**.
4. Select **Apply**.

For example, the screenshots in this procedure use **Thousands** for **Scale**, 0 for **Decimal Points**, and $ for **Prefix**. A value of 700000 is therefore displayed as $700k in the planning sheet.

A prefix or suffix changes the displayed value. It doesn't change the underlying data input value. Scale and percentage display also affect only how the value appears; they don't change the stored value.

For example, a stored value of 1,234,567 displayed with **Thousands**, 0 **Decimal Points**, a $ **Prefix**, and a K **Suffix** appears as $1,235K. The stored value remains 1,234,567.

### Set the desired trend

Use **Desired Trend** to identify which direction represents a favorable result for the selected nodes:

- **Increase** indicates that a higher value is favorable.
- **Decrease** indicates that a lower value is favorable.

Choose the direction that applies to the selected nodes.

### Configure simulation settings

The **Simulation** section contains controls for configuring a simulation slider for the selected nodes.

- **Slider Right to** specifies the simulation direction or destination. The available choices include **Positive Simulation**.
- **Value Range (+/-)** specifies the range used by the simulation slider. The value must be greater than or equal to 10.

For example, select **Positive Simulation** and enter 100 for **Value Range (+/-)** to configure a positive simulation range of 100. Configure the setting according to the scenario you want users to evaluate.

### Apply or cancel the changes

After you configure the required settings, review the selection and the values in the Bulk Edit pane, and then select **Apply**. The pane closes after the changes are applied, a confirmation appears, and the selection is cleared. Review the updated nodes before starting another bulk operation.

[![Screenshot of the Bulk Edit pane with the Data Input value, Include in total, number formatting, desired trend, and simulation settings configured.](../media/planning-row-model/how-to-bulk-edit-format-row-models/apply-bulk-edit-configuration.png)](../media/planning-row-model/how-to-bulk-edit-format-row-models/apply-bulk-edit-configuration.png#lightbox)

- **Apply** applies the configured changes to the selected nodes.
- **Cancel** closes the pane without applying the pending changes.
- **Delete** removes the selected nodes and their child nodes. Confirm the deletion when prompted.

Review the selected nodes before applying changes or deleting nodes. The Bulk Edit pane warns that configured values replace the corresponding values in all selected rows.

## Verify the changes in the planning sheet

After you apply the Data Input configuration, return to the planning sheet to verify the result.

1. In the row model, confirm that the selected nodes show **Data Input** and the configured default value.
2. Select **Back to Home** to return to the planning sheet.

The row model in the following example shows the configured default value of 700000 for both selected nodes.

[![Screenshot of the selected row model nodes displaying the Data Input type and configured default value of 700000.](../media/planning-row-model/how-to-bulk-edit-format-row-models/set-data-input-default-value.png)](../media/planning-row-model/how-to-bulk-edit-format-row-models/set-data-input-default-value.png#lightbox)

The planning sheet displays the updated value with the configured number format. In this example, the value appears as **$700k** because **Scale** is set to **Thousands**, **Decimal Points** is set to **0**, and **Prefix** is set to **$**.

[![Screenshot of the planning sheet displaying the updated value with a dollar prefix and thousands scale.](../media/planning-row-model/how-to-bulk-edit-format-row-models/verify-formatted-value-in-planning-sheet.png)](../media/planning-row-model/how-to-bulk-edit-format-row-models/verify-formatted-value-in-planning-sheet.png#lightbox)

## Filter row model nodes

After reviewing the bulk edit results, use the row model filters to find specific nodes for a subsequent bulk edit. This workflow is separate from configuring and applying the changes described earlier. The available filters are **Row Name**, **Type**, and **Aggregation**.

[![Screenshot of the Row Name, Type, and Aggregation filters in the row model.](../media/planning-row-model/how-to-bulk-edit-format-row-models/filter-row-model-nodes-in-model-builder.png)](../media/planning-row-model/how-to-bulk-edit-format-row-models/filter-row-model-nodes-in-model-builder.png#lightbox)

| Filter | Description |
| --- | --- |
| **Row Name** | Searches for nodes by row name. |
| **Type** | Filters nodes by type, such as Data Source, Data Input, Formula, or Aggregate. |
| **Aggregation** | Filters nodes by aggregation method, such as None, Sum, Minimum, Maximum, or Average (Children). |

Within the **Type** and **Aggregation** filters, selected values use **Or** logic. For example, selecting **Data Input** and **Formula** displays nodes of either type. Conditions across different filter columns use **And** logic. For example, selecting **Data Input** under **Type** and **Sum** under **Aggregation** displays only nodes that meet both conditions.

Filtered results appear as a flat list of matching nodes without their parent hierarchy. The **Row Name** filter provides a single search box; it doesn't support combining multiple name conditions.

To filter the row model:

1. Open the filter dropdown for **Row Name**, **Type**, or **Aggregation**.
2. Enter a row-name search term or select the required values.
3. Select **Apply Filter**.
4. Review the filtered nodes and select the checkboxes beside the nodes that you want to update.
5. Select **Bulk Edit** and configure the required changes.

Select **Clear All** to remove the selections in a filter. Select **Apply Filter** to apply the updated filter criteria. Only **Row Name**, **Type**, and **Aggregation** are filterable.

## Benefits and considerations

Bulk Edit helps reduce repetitive configuration work when you need to update multiple row model nodes.

- **Efficiency:** Configure multiple selected nodes in one operation.
- **Consistency:** Apply the same node type and formatting settings across the selection.
- **Period-specific configuration:** Configure closed and open periods independently.
- **Control over totals:** Include or exclude selected nodes from parent totals.
- **Faster selection:** Filter nodes by row name, type, and aggregation before bulk editing.

Consider the following when you use Bulk Edit:

- The settings you configure apply to all selected nodes. Check the selection before you apply changes.
- Closed Period and Open Period configurations are independent. Leave a period at **Select Configuration** when you don't want to change it.
- **Include in total** controls whether selected nodes contribute to their parent total.
- The Row Name, Type, and Aggregation filters work together. When you apply multiple filters, the results must meet all applied conditions.
- The displayed number format doesn't change the underlying value.
- Review the selected nodes and configuration before selecting **Delete**. Deleting a node also removes its child nodes and requires confirmation.
- Verify the selection and settings before you select **Apply**, because the configured values replace the corresponding values in all selected rows.

---

## Feedback

Was this page helpful?

Yes

No

No

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

Ask Learn

Ask Learn

 Suggest a fix?

---

## Additional resources
