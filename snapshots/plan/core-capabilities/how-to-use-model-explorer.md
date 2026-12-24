---
title: "Explore planning models"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/core-capabilities/how-to-use-model-explorer](https://learn.microsoft.com/en-us/fabric/iq/plan/core-capabilities/how-to-use-model-explorer) · Last updated on **2026-12-24**

<!-- /meta -->
Documentation index: https://learn.microsoft.com/llms.txt

Table of contents 

Exit editor mode

---

Note

Access to this page requires authorization. You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Explore planning models

Summarize this article for me

Model Explorer lets you interactively inspect, compare, and analyze numbers from your semantic model and planning sheets, without exporting data to Excel for pivot tables or writing SQL queries. You can pick any cell in the grid to compare values, explain changes, or spot anomalies in place.

When you first bring a semantic model into a workspace or implementation, you often need a fast way to explore its values before building full reports or planning views. Model Explorer provides a dedicated pivot-style grid for exploring model data directly.

## Prerequisite

Connect or add a semantic model to the plan item.

## Get to know the workspace

Spend a few minutes getting familiar with the comparison controls, composition pane, and analysis panels before diving into deeper model checks.

1. Open the **Explorer** side pane and select **Explore** from the **Data** section to open the Model Explorer.
2. Assign row and column dimensions to the corresponding data wells.
3. Drag your primary measure into **Values** to set the analysis baseline. The grid only displays the measures you add to the **Values** bucket. To run side-by-side comparisons and variance calculations, add secondary measures to **Compare Values**.

   [![Screenshot of assigning measures to the Values and Compare Values data wells.](../media/core-capabilities/how-to-use-model-explorer/assign-data-open-explorer-pane.png)](../media/core-capabilities/how-to-use-model-explorer/assign-data-open-explorer-pane.png#lightbox)
4. Use the **Explore** ribbon to access analysis options such as comparison, composition, drill through, and trend.
5. Change the default grid layout to **Tree** to view hierarchical relationships and contributions.

   [![Screenshot of the tree view layout.](../media/core-capabilities/how-to-use-model-explorer/tree-view-option.png)](../media/core-capabilities/how-to-use-model-explorer/tree-view-option.png#lightbox)
6. Select the **Expand** icon at the far right of the ribbon to reveal all feature labels, or collapse the ribbon to give the grid more room.
7. Format the grid by toggling row and column totals, setting number scaling from **Quick Format**, and adjusting decimal precision. Select a cell from the grid to enable analysis features such as Composition, Drill Through, Trend, Distribution, Decomposition, and Relationship.

   [![Screenshot of the ribbon with number formatting options like scaling and analysis options such as composition and drill through.](../media/core-capabilities/how-to-use-model-explorer/layout-number-formatting-analysis.png)](../media/core-capabilities/how-to-use-model-explorer/layout-number-formatting-analysis.png#lightbox)
8. Select the double-arrow icon at the far right below the ribbon to open filter panels for each dimension. From there, apply basic filters, set advanced conditions, or rank members with Top N.

   [![Screenshot of enabling the filter pane and selecting dimension categories from each panel.](../media/core-capabilities/how-to-use-model-explorer/enable-filters-select-dimensions.png)](../media/core-capabilities/how-to-use-model-explorer/enable-filters-select-dimensions.png#lightbox)

## Compare measures

Comparisons let you evaluate every measure in the grid against a reference without creating separate "vs. prior year" measures or writing manual offset formulas. Select the gear icon on the **Comparison** control in the toolbar to select a comparison type and toggle output columns.

### Comparison against another period, measure, or selection

- **Prior period**: Compares values against earlier periods by shifting the measure according to **Offset** and **Period**. Variance fields populate only when matching prior data exists; for example, 2024 variance fields remain blank because the sample dataset lacks 2023 data.

[![Screenshot of comparing values from the previous year by setting the offset to -1 and period to year.](../media/core-capabilities/how-to-use-model-explorer/prior-period-comparison-option.png)](../media/core-capabilities/how-to-use-model-explorer/prior-period-comparison-option.png#lightbox)

- **Baseline measure**: Compares values against a measure assigned to the **Compare Values** data well, for example, measuring actuals against a baseline or cost measure.

[![Screenshot of comparing sales amount with COGS by using the baseline measure option.](../media/core-capabilities/how-to-use-model-explorer/baseline-comparison-configuration.png)](../media/core-capabilities/how-to-use-model-explorer/baseline-comparison-configuration.png#lightbox)

- Freeze selection: Compares against a frozen filter selection (for example, isolating a specific channel against all channels).

### Comparison against the grid itself (instant calculation)

- **% of parent**: Compares against the immediate parent row and calculates the percentage contribution to the parent.

[![Screenshot of the percent of parent comparison option.](../media/core-capabilities/how-to-use-model-explorer/percentage-parent-comparison.png)](../media/core-capabilities/how-to-use-model-explorer/percentage-parent-comparison.png#lightbox)

- **% of grand total**: This comparison option displays each row's share of the active column's total (such as Grand Total, 2025, or 2026 Total), with each period's top-level *All* and *Channel* rows equaling 100.00%.

[![Screenshot of the percentage of grand total comparison option.](../media/core-capabilities/how-to-use-model-explorer/percentage-grand-total-comparison.png)](../media/core-capabilities/how-to-use-model-explorer/percentage-grand-total-comparison.png#lightbox)

- **None**: Displays base values only while still supporting rank.

[![Screenshot of the ranking option when comparison is set to none.](../media/core-capabilities/how-to-use-model-explorer/rank-none-comparison.png)](../media/core-capabilities/how-to-use-model-explorer/rank-none-comparison.png#lightbox)

### Available output columns

Depending on the selected comparison type, you can enable the following columns. Unavailable outputs appear disabled with an explanation:

- Value: The measure value itself.
- Rank: Position among siblings (where `1` is largest).
- Delta: Current value minus the reference value.
- Delta %: Percentage change relative to the reference.
- Percent: Share relative to parent or total.
- Index: Indexed value relative to the reference (`100` as baseline; `108` indicates 8% above).

## Analyze measure composition

Composition ("What is this number made of?") shows how the selected cell breaks down across a chosen dimension (such as country or product).

1. Select a cell to analyze and select **Composition** to open the composition side pane.

   [![Screenshot of selecting a cell and selecting the Composition option.](../media/core-capabilities/how-to-use-model-explorer/select-cell-composition-side-pane.png)](../media/core-capabilities/how-to-use-model-explorer/select-cell-composition-side-pane.png#lightbox)

   The **Summary** tab shows the following metrics:

   - **Total**: The combined value of the selected cell across all breakdown members.
   - **Top Share**: The percentage of the total value held by the single largest member, for example, *Home Appliances*.
   - **K80**: The number of top members needed to reach 80% of the total value (a low count signals concentration; a high count signals an even spread).
   - **HHI**: The Herfindahl-Hirschman Index measuring overall concentration (calculated from squared member shares, where higher values indicate greater concentration).
   - **Member shares**: The contribution of each individual dimension category (member) expressed as a percentage of the total.
2. Select a dimension category to drill down and display the contribution of child members under the selected category. For example, when you select the Home Appliances product category, the composition window shows the values for child categories such as *Refrigerators*, *Lamps*, and *Microwaves*.

   [![Screenshot of the drill down option for the Home appliances category showing all the subcategory contributions.](../media/core-capabilities/how-to-use-model-explorer/drill-down-product-sub-category.png)](../media/core-capabilities/how-to-use-model-explorer/drill-down-product-sub-category.png#lightbox)
3. Select a different dimension from **Breakdown** to update the drill-down.

   [![Screenshot of changing the breakdown dimension in the composition side pane.](../media/core-capabilities/how-to-use-model-explorer/change-breakdown-dimension.png)](../media/core-capabilities/how-to-use-model-explorer/change-breakdown-dimension.png#lightbox)
4. Select the **Pareto & ABC** tab to analyze how evenly or unevenly a selected cell's total value is distributed across breakdown members.

   **Pareto Metrics**

   - Top 20% share: The percentage of the total value held by the top 20% of members. Higher values indicate that a small subset of members drives most of the result.
   - Gini: Measures overall distribution inequality across members from `0` (equal distribution across all members) to `1` (maximum concentration in a single member). Higher values indicate greater concentration.

   **ABC Classification**

   Members are ranked from highest to lowest value and grouped by cumulative share of the total:

   - Class A (up to 80%): Top-contributing members that account for the first 80% of the value.
   - Class B (up to 95%): Mid-tier members that bring cumulative value from 80% up to 95%.
   - Class C (remainder): Remaining members making up the final 5%, typically representing lower-value or long-tail contributors.

   Each bar in the chart represents the contribution of each dimension category to the total. The line represents the cumulative contribution.

   [![Screenshot of the Pareto and ABC tab showing the Hold and GINI metrics and the ABC analysis.](../media/core-capabilities/how-to-use-model-explorer/abc-pareto-analysis.png)](../media/core-capabilities/how-to-use-model-explorer/abc-pareto-analysis.png#lightbox)
5. Select a bar to drill down and view the contribution of child categories. For example, select the *Audio* bar to view analysis metrics for contributing categories such as *Bluetooth Headphones*, *MP4 & MP3*, and *Recording Pen*.

   [![Screenshot of the drill down option the Pareto and ABC tab showing the subcategories under the Audio category.](../media/core-capabilities/how-to-use-model-explorer/pareto-drill-down.png)](../media/core-capabilities/how-to-use-model-explorer/pareto-drill-down.png#lightbox)
6. Repeat the steps to drill down further, or select a category under *Drill-down* to roll up to its parent category.

   [![Screenshot of the drill down hierarchy shown in the Pareto and ABC tab.](../media/core-capabilities/how-to-use-model-explorer/roll-up-option.png)](../media/core-capabilities/how-to-use-model-explorer/roll-up-option.png#lightbox)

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
