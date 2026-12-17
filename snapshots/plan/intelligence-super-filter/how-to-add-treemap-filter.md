---
title: "Super filter: Add a treemap filter"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/intelligence-super-filter/how-to-add-treemap-filter](https://learn.microsoft.com/en-us/fabric/iq/plan/intelligence-super-filter/how-to-add-treemap-filter) · Last updated on **2026-12-17**

<!-- /meta -->
Documentation index: https://learn.microsoft.com/llms.txt

Table of contents 

Exit editor mode

---

Note

Access to this page requires authorization. You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Super filter: Add a treemap filter

Summarize this article for me

Use the treemap filter to visualize hierarchical data and filter reports by selecting categories. The size of each tile represents the relative value of a category, making it easy to identify major contributors while interacting with the data.

## Configure a treemap filter

Follow these steps to set up a treemap filter in your report or dashboard. Once added, you can select individual tiles or drag across multiple categories to dynamically filter data across your visuals.

1. Add a **Super Filter** visual.
2. Assign multiple dimensions or a hierarchical dimension to the **Category** bucket.
3. In the **Super Filter** ribbon, select **Treemap** from **Quick Mode**.

   [![Screenshot showing dimensions assigned to the Category bucket and Treemap selected from Quick Mode in the Super Filter ribbon.](../media/intelligence-super-filter/how-to-add-treemap-filter/select-treemap-type-assign-dimensions.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/select-treemap-type-assign-dimensions.png#lightbox)
4. In the **Super Filter** ribbon, go to **Properties** to customize settings such as the tile selection method. Customize the treemap colors and appearance from the **Style** tab.

   [![Screenshot of the Super Filter treemap Properties pane with the lasso tile selection method selected.](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-properties-tiling-method-lasso.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-properties-tiling-method-lasso.png#lightbox)
5. Select a specific tile to filter by one category.

   [![Screenshot of selecting a single tile to filter the bookcases category.](../media/intelligence-super-filter/how-to-add-treemap-filter/select-tile-bookcases-filter.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/select-tile-bookcases-filter.png#lightbox)
6. Select and drag to filter across multiple categories.

   [![Screenshot of filtering multiple categories: Bookcases, Paper, and Storage.](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-drag-select-filter-multiple-categories.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-drag-select-filter-multiple-categories.png#lightbox)
7. Assign a measure to the **Others** data well to scale tile sizes based on each category's proportional value. The treemap also shows the measure value within each tile.

   [![Screenshot of adding a measure to the Others data well to scale treemap tiles and show each category's value.](../media/intelligence-super-filter/how-to-add-treemap-filter/add-measure-scale-tile-category.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/add-measure-scale-tile-category.png#lightbox)

## Treemap filter customizations

To customize the visual layout and selection behavior, in the **Super Filter** ribbon, go to **Properties** > **General** > **Display & Layout**.

Use the **Style** tab to customize the appearance and tile colors.

Go to the **Data** tab to configure ranking, number formatting, and other data-driven options.

### Tiling method

Controls how the treemap layout arranges category tiles within the visual area. Select a layout style based on your visualization preferences:

- Squarified: (Default) Renders tiles with aspect ratios close to a square, making relative sizes easier to compare visually.
- Binary: Recursively splits the visual area into balanced horizontal and vertical sub-sections.
- Slice: Divides categories into horizontal stacked rows.
- Dice: Divides categories into vertical side-by-side columns.
- Alternating column: Alternates between horizontal rows and vertical columns across nested hierarchy levels.

[![Screenshot of supported layout options such as Squarified, Binary, Slice, Dice, and Alternating column.](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-layout-type-options.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-layout-type-options.png#lightbox)

### Lasso type

Set the **Lasso Type** to **Inclusive** to display the selected categories in the related table, matrix, or chart visuals.

[![Screenshot of setting the lasso type setting to inclusive and showing only the selected categories in the table visual.](../media/intelligence-super-filter/how-to-add-treemap-filter/lasso-type-inclusive-option.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/lasso-type-inclusive-option.png#lightbox)

Set **Lasso Type** to **Exclusive** to filter out the selected categories and display all other data in your connected visuals.

[![Screenshot of setting the lasso type to exclusive and showing only the unselected categories in the table visual.](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-lasso-type-exclusive-option.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-lasso-type-exclusive-option.png#lightbox)

### Category color

Customize your treemap's category colors by selecting individual shades manually or importing a custom palette through a theme URL. In the **Properties** pane, go to **Style** > **Layout Style** to customize the appearance of the treemap.

**Canvas theme**: Select **Edit Colors** to set colors for each dimension category.

[![Screenshot of using Edit Colors with the Canvas theme option to set colors for each treemap category.](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-colors-canvas-theme.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-colors-canvas-theme.png#lightbox)

**Theme URL**: Select **Edit Colors** to launch the palette generator, where you can select tiles and assign custom colors using the palette icon. Copy the final theme URL and paste it into the **Configure Category Style** window to apply your custom theme.

[![Screenshot of the Configure Category Style window applying treemap category colors from a custom theme URL.](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-theme-url.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-theme-url.png#lightbox)

### Space between nodes

Controls the width of the boundary lines that separate individual child categories within the treemap.

### Space between groups

Controls the width of the border or spacing that separates top-level parent categories in the treemap layout.

### Ranking

You can enable ranking for treemap categories when you add a measure to the **Others** data well.

[![Screenshot of the Data tab with the Ranking switch enabled and Rank Type and Value set for treemap categories.](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-ranking.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-ranking.png#lightbox)

Follow these steps to configure ranking:

1. Go to the **Data** tab and enable the **Ranking** switch.
2. Set **Rank Type** to **Top** or **Bottom** to display the best- or least-performing categories.
3. Enter a count in the **Value** field to specify how many categories to display (for example, 2 for top 2 or 3 for bottom 3).
4. If you add multiple measures to the **Others** data well, the first measure determines the tile sizes. Use any additional measure to rank the categories (for example, using *Profit* to drive ranking).
5. In **Apply To**, choose the dimension (such as *Category* or *Sub-Category*) that you want to rank.
6. Categories that don't meet the ranking criteria are aggregated into an *Others* tile. Enable **Hide Others** to remove this aggregated tile from the treemap.

   [![Screenshot of the Data tab with Ranking enabled, showing Rank Type, Value, Apply To, and Hide Others settings for a treemap.](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-ranking-configuration.png)](../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-ranking-configuration.png#lightbox)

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
