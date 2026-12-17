---
title: "Super filter: Add a measure filter"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/intelligence-super-filter/how-to-add-measure-filter](https://learn.microsoft.com/en-us/fabric/iq/plan/intelligence-super-filter/how-to-add-measure-filter) · Last updated on **2026-12-16**

<!-- /meta -->
Documentation index: https://learn.microsoft.com/llms.txt

Table of contents 

Exit editor mode

---

Note

Access to this page requires authorization. You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Super filter: Add a measure filter

Summarize this article for me

A measure filter combines a dual-ended numeric range slider with categorical or hierarchical dimensions (such as products, locations, or organizational levels), so you can filter data based on calculated metric thresholds.

When to use a measure filter:

- Quick, exploratory visual filtering across calculated measures alongside categorical lists or multi-level hierarchies.
- Adjust performance or value thresholds dynamically to see how specific entities (such as products, locations, or departments) shift or drop out of view as criteria change.

## Configure a measure filter

Follow these steps to set up a measure filter in your report. After you add it, you can adjust the minimum and maximum slider handles to dynamically filter data based on metric thresholds.

1. Add a **Super Filter** visual.
2. Assign a categorical dimension or multiple dimensions to form a hierarchy to the **Category** bucket. When you add a single category, Fabric creates a Facet filter. If you add multiple dimensions, it converts to a Hierarchy filter.

   [![Screenshot of single category facet filter and hierarchy filter created for multiple categories.](../media/intelligence-super-filter/how-to-add-measure-filter/single-multi-category-assignment.png)](../media/intelligence-super-filter/how-to-add-measure-filter/single-multi-category-assignment.png#lightbox)
3. Assign a measure to the **Others** field to add a slider for filtering metric values.
4. In the **Super Filter** ribbon, select **Measure** from **Quick Mode**.
5. Drag the start or end handles on the dual-ended slider to set the minimum and maximum measure thresholds. If a category's measure value falls inside the selected slider range, its checkbox is automatically selected.

   [![Animation showing a pie chart changing according to the measure filter selections.](../media/intelligence-super-filter/how-to-add-measure-filter/drag-measure-slider-handle.gif)](../media/intelligence-super-filter/how-to-add-measure-filter/drag-measure-slider-handle.gif#lightbox)

## Measure filter customizations

To customize the measure filter, select **Properties** in the **Super Filter** ribbon, and then go to **General** > **Global** for slider range settings.

Use the options in the **Hierarchy** section to customize how parent and child levels appear in your filter.

Customize the filter appearance from the **Style** tab.

### Range

Controls how the slider filters your metric values:

- **Between**: Restricts data to a custom range using both start (minimum) and end (maximum) handles.
- **Less than or equal to**: Sets a single upper limit, showing only values below or equal to the selected threshold.
- **More than or equal to**: Sets a single lower limit, showing only values at or above the selected threshold.

### Step

Sets the interval size (for example, increments of 10, 100, or 1,000) that the slider snaps to when dragged, ensuring smooth and meaningful steps for your dataset.

[![Screenshot of range and step settings in the properties pane of the measure filter.](../media/intelligence-super-filter/how-to-add-measure-filter/range-step-measure-filter-setting.png)](../media/intelligence-super-filter/how-to-add-measure-filter/range-step-measure-filter-setting.png#lightbox)

### Select type

Set the interface to select items from the hierarchy. Select **Checkbox** or **List**.

### Enable dropdown

When you turn on the **Enable Dropdown** option, the full hierarchy stays collapsed until you open the dropdown to view and select categories. This feature keeps large hierarchies from taking up dashboard space until you need the filter.

[![Animation showing the enable dropdown option and opening the filter pane by selecting the dropdown icon.](../media/intelligence-super-filter/how-to-add-measure-filter/enable-dropdown-option.gif)](../media/intelligence-super-filter/how-to-add-measure-filter/enable-dropdown-option.gif#lightbox)

### Default expand to level

Sets how many hierarchy levels are expanded automatically when the filter or visual first loads, keeping deeper branches collapsed until a user expands them.

### Parent-child indent

Adjusts the horizontal indentation between parent and child nodes so nested levels are visually distinct and easy to scan.

[![Screenshot of setting the parent child indent to 50 pixels.](../media/intelligence-super-filter/how-to-add-measure-filter/parent-child-indent-setting.png)](../media/intelligence-super-filter/how-to-add-measure-filter/parent-child-indent-setting.png#lightbox)

### Child count

Shows or hides the number of child items associated with each parent node so users can see branch size at a glance.

[![Screenshot of enabling the child count for each hierarchy level.](../media/intelligence-super-filter/how-to-add-measure-filter/child-count-setting-measure-filter.png)](../media/intelligence-super-filter/how-to-add-measure-filter/child-count-setting-measure-filter.png#lightbox)

### Child count type

Specifies what the child count reflects, such as total direct (immediate) or leaf-level children.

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
