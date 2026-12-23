---
title: "Configure filter context awareness"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/planning-how-to-configure-filter-context](https://learn.microsoft.com/en-us/fabric/iq/plan/planning-how-to-configure-filter-context) · Last updated on **2026-12-23**

<!-- /meta -->
Documentation index: https://learn.microsoft.com/llms.txt

Table of contents 

Exit editor mode

---

Note

Access to this page requires authorization. You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Configure filter context awareness

Summarize this article for me

Context awareness ensures that the content you manually entered or formatted, such as comments, notes, headers, conditional formatting, data inputs, and locked cells, automatically responds to the current filter context.

For example, if you enter a comment for Q4 and then apply a filter for Q1, the planning sheet must display the comment associated with Q1, if available, instead of the Q4 note. Similarly, headers, locked cells, and conditional formatting dynamically update to reflect the content and settings applicable to the selected filter context.

## Sample scenario without filter context

Consider the following planning sheet, which displays Gross Profit in USD across product categories and subcategories for all continents. The data is organized by *Year* and *Quarter*, so you can compare gross profit across categories and time periods.

[![Screenshot of a planning sheet showing Gross Profit USD by category and subcategory for 2025 and 2026 quarters, with Continent set to All.](media/planning-how-to-configure-filter-context/sample-scenario.png)](media/planning-how-to-configure-filter-context/sample-scenario.png#lightbox)

You can use filters such as the *Continent* and *Year* filters to narrow the data to a specific continent and time period and analyze the corresponding values.

[![Screenshot of a planning sheet showing Gross Profit USD by category for 2026 Qtr 1 and Qtr 2, with Year filtered to 2026 and Continent to Americas and Asia Pacific.](media/planning-how-to-configure-filter-context/continent-year-filters.png)](media/planning-how-to-configure-filter-context/continent-year-filters.png#lightbox)

Note

To add a dimension filter that isn't available, select **+** in the **Page level** or **Global level** sections in the filter pane, and select the dimension you want to add as a filter.

Page level filters scope to the current sheet and global level filters apply to all sheets in an item.

In the following image, you add a comment that is specific to the Asia Pacific region.

[![Screenshot of a planning sheet filtered to Asia Pacific, with a comment on Milk & Cream Qtr 2 reading 'Include profit from skim milk for Asia Pacific region.'.](media/planning-how-to-configure-filter-context/add-comment-after-filter.png)](media/planning-how-to-configure-filter-context/add-comment-after-filter.png#lightbox)

Without filter context in the planning sheet, a comment that you added for the *Asia Pacific* region also appears when you filter to other regions, which is undesirable.

[![Screenshot of a planning sheet filtered to Continent: Europe, still showing the Asia Pacific comment on Milk & Cream Qtr 2, marked with a red X as incorrect.](media/planning-how-to-configure-filter-context/invalid-comment-wrong-context.png)](media/planning-how-to-configure-filter-context/invalid-comment-wrong-context.png#lightbox)

So you configure filter context in the planning sheet to ensure that notes, comments, headers, data inputs, conditional formatting, and writeback payloads dynamically reflect changes in filter selections.

This article explains how to configure filter context and describes its effects on each of these elements.

## Set up filter context

1. To enable context awareness, select **Planning** > **Filter context** > **Settings**.

   [![Screenshot of the Planning tab with the Filter context dropdown expanded, showing the Settings option highlighted.](media/planning-how-to-configure-filter-context/select-filter-context.png)](media/planning-how-to-configure-filter-context/select-filter-context.png#lightbox)
2. Turn on **Enable Filter Context** in **Filter Context Settings**. This action also turns on the **Notes** and **Comments** switches and attaches them to the sheet's filtered context so they respond dynamically to filter selections.

   [![Screenshot of the Filter Context Settings dialog with the Filter Context, Notes, and Comments switches turned on and highlighted.](media/planning-how-to-configure-filter-context/toggle-on-filter-context.png)](media/planning-how-to-configure-filter-context/toggle-on-filter-context.png#lightbox)
3. In the **Configure Dimensions** box, select the dimensions that you want to use as filters.

   [![Screenshot of the Configure Dimensions box highlighted, showing Continent and Sub Region chips and a Select Dimension list with both options checked.](media/planning-how-to-configure-filter-context/select-dimensions.png)](media/planning-how-to-configure-filter-context/select-dimensions.png#lightbox)
4. Select **Save**. If the planning sheet contains existing elements like notes or comments, a confirmation prompt appears asking you if it can remove them. Select **Confirm** to proceed.

   [![Screenshot of Filter Context Settings with Save highlighted and a Confirm Action dialog on top, with the Confirm button highlighted.](media/planning-how-to-configure-filter-context/save.png)](media/planning-how-to-configure-filter-context/save.png#lightbox)
5. The selected dimensions appear as **separate context filters**. Use these filters to filter the planning sheet data.

   [![Screenshot of the Filter pane with the Context section highlighted, showing Continent and Sub Region context filters beside a Gross Profit planning sheet.](media/planning-how-to-configure-filter-context/context-filter.png)](media/planning-how-to-configure-filter-context/context-filter.png#lightbox)

## Filter context in notes and comments

1. Make a filter selection, and then enter a note or comment relevant to the selected category.

   [![Screenshot of a Gross Profit planning sheet with Europe selected in the Continent context filter and a comment by Reed Smith on the All Qtr 2 cell.](media/planning-how-to-configure-filter-context/add-comment-after-context-filter.png)](media/planning-how-to-configure-filter-context/add-comment-after-context-filter.png#lightbox)
2. Change the filter selection, and then enter another note or comment.
3. Filter context displays the relevant notes and comments based on the filter selection.

   [![Animation of a Gross Profit planning sheet showing different comments appear as the Continent context filter selection changes.](media/planning-how-to-configure-filter-context/filter-context.gif)](media/planning-how-to-configure-filter-context/filter-context.gif#lightbox)
4. Filter context works for multiple dimension selections as well. Select all the dimensions you want to use as filters while [configuring filter context](#set-up-filter-context).

## Filter context in sheet headers

Configure the filter context for the dimensions you want to use in the header. Then, select those dimensions when configuring the header presets.

For example, if you want to display *Continent* and *Year* dimensions in the header that change dynamically based on applied filters, configure filter context for both these dimensions and then select them one by one in header presets.

[![Screenshot of header preset Filter menu listing Continent and Year, both highlighted.](media/planning-how-to-configure-filter-context/configure-header-preset.png)](media/planning-how-to-configure-filter-context/configure-header-preset.png#lightbox)

The header preset looks as shown in the following image, with dynamic filter labels and value placeholders. Format the appearance, style, and fonts as needed.

[![Screenshot of a planning sheet header in edit mode, showing dynamic filter label and value placeholders for Continent and Year.](media/planning-how-to-configure-filter-context/filters-header.png)](media/planning-how-to-configure-filter-context/filters-header.png#lightbox)

In the following image, header presets dynamically reflect the current filter selections, helping users quickly understand the data displayed in the planning sheet.

[![Animated screenshot of changing Continent and Year filters, with the sheet header text updating to match each selection.](media/planning-how-to-configure-filter-context/headers-filter-context.gif)](media/planning-how-to-configure-filter-context/headers-filter-context.gif#lightbox)

## Filter context in data input columns

Manual data entry fields such as numeric input, text, person, checkbox, or dropdown list, also respond to the context filter selections.

Observe how the data inputs change according to the filter selections in the following images.

For *Asia Pacific* region:

[![Screenshot of the Filter pane with Asia Pacific selected and the sheet showing region-specific Q3 projections, notes, contacts, and Single Select statuses.](media/planning-how-to-configure-filter-context/data-input-columns-asia-pacific-region.png)](media/planning-how-to-configure-filter-context/data-input-columns-asia-pacific-region.png#lightbox)

For *Europe* region:

[![Screenshot of the Filter pane with Europe selected and the sheet showing Europe-specific Q3 projections, review checkboxes, notes, contacts, and Single Select statuses.](media/planning-how-to-configure-filter-context/data-input-columns-europe-region.png)](media/planning-how-to-configure-filter-context/data-input-columns-europe-region.png#lightbox)

## Filter context in locked cells

You can lock one or more cells before or after entering data input values to prevent other users from entering values or overwriting them.

When you distribute a parent cell value to the child cells below, locked cells remain unaffected. You can lock cells with existing values to retain those values without getting affected by distribution. You can also lock empty cells to keep them empty while other cells are allocated.

Configuring filter context ensures that the relevant cells remain locked when you change filter selections.

[![Animation of a planning sheet where locked cells stay locked for the selected region as the filter context changes in the Filter pane.](media/planning-how-to-configure-filter-context/locked-cells-filter-context.gif)](media/planning-how-to-configure-filter-context/locked-cells-filter-context.gif#lightbox)

## Filter context in measure headers

You can configure individual measure headers to reflect context filter selections.

1. Double-click the measure header and select **Ctrl + Space** to open the suggestions panel. The list of context filters appears in the suggestions list.
2. Select the filter name to append it to the measure header.

   [![Screenshot of adding a context filter to a measure header from the suggestions panel, with Continent and Year filters shown in the Filter pane.](media/planning-how-to-configure-filter-context/measure-header-add-filter-dimension.png)](media/planning-how-to-configure-filter-context/measure-header-add-filter-dimension.png#lightbox)

Notice how the measure header displays the filter selection relevant to the current context.

[![Screenshot of a planning sheet with measure headers showing Gross Profit USD - Asia Pacific, matching the Continent filter selected in the Filter pane.](media/planning-how-to-configure-filter-context/filter-context-measure-header.png)](media/planning-how-to-configure-filter-context/filter-context-measure-header.png#lightbox)

## Filter context in writebacks

Planning sheet writeback captures each filter dimension in a separate column.

[![Screenshot of a planning sheet filtered to Asia Pacific and 2026, with writeback data showing Continent and Year captured in separate columns.](media/planning-how-to-configure-filter-context/filter-context-writeback-data.png)](media/planning-how-to-configure-filter-context/filter-context-writeback-data.png#lightbox)

The planning sheet preserves filter context when writing back data inputs, comments, and notes. Each combination of filter selections, such as *Continent* and *Year*, is captured across separate rows in the writeback data, with each row associated with the corresponding category and subcategory.

[![Screenshot of a SQL query Results tab with writeback data grouped by filter combinations of Continent and Year, highlighted in red boxes.](media/planning-how-to-configure-filter-context/filter-combination-writeback.png)](media/planning-how-to-configure-filter-context/filter-combination-writeback.png#lightbox)

## Filter context in connected planning

When you set up context filters, the planning sheet shows integrated values based on the selected filter context.

For example, consider a planning sheet that shows yearly profitability data.

[![Screenshot of a Gross Profit report by Category, Sub category with yearly profit values in thousands.](media/planning-how-to-configure-filter-context/planning-sheet-yearly-profit-report.png)](media/planning-how-to-configure-filter-context/planning-sheet-yearly-profit-report.png#lightbox)

To integrate an external data source with a different granularity, such as quarterly discount values, create an Infobridge query from the source.

[![Screenshot of an Infobridge query showing Promo Sales percentage by Category, Sub Category, and Continent, with 2025 quarterly columns Q1âQ4 highlighted.](media/planning-how-to-configure-filter-context/infobridge-query.png)](media/planning-how-to-configure-filter-context/infobridge-query.png#lightbox)

Then, integrate the required measures from the query into the planning sheet from the **Queries** section in the **Data** pane.

[![Screenshot of a planning sheet with Sum of Promo Sales percentage columns added for 2025 and 2026 after selecting Promo Sales percentage column from Query 4 in the Data pane.](media/planning-how-to-configure-filter-context/integrate-bridge-measure.png)](media/planning-how-to-configure-filter-context/integrate-bridge-measure.png#lightbox)

Because the planning sheet displays data at the year level while the Infobridge source contains data at the quarter level, the quarterly discount values are aggregated for each year in the yearly profitability report.

The integrated query values also respond to the selected *Continent* context filter, so you can view the values for the selected continent.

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
