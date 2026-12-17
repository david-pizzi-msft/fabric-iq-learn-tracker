---
title: "Configure rollup aggregation in a row model"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/planning-row-model/how-to-rollup-aggregation](https://learn.microsoft.com/en-us/fabric/iq/plan/planning-row-model/how-to-rollup-aggregation) · Last updated on **2026-12-16**

<!-- /meta -->
Documentation index: https://learn.microsoft.com/llms.txt

Table of contents 

Exit editor mode

---

Note

Access to this page requires authorization. You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Configure rollup aggregation in a row model

Summarize this article for me

Rollup aggregation determines how values from lower-level members are combined when you view a row model at a higher hierarchy level. Configure rollup aggregation for rows in a row model template. For example, you can use **Sum** to add salaries and wages across departments, or **Maximum** to show the highest value across those departments.

The **Aggregation** setting controls how values are aggregated across time periods, such as months, quarters, and years. The **Rollup Aggregation** setting controls how values from lower-level hierarchy members are combined when you view the row model at a higher hierarchy level.

## Configure rollup aggregation

Before you begin, ensure that you have:

- A planning sheet with a row model.
- The row model contains a template that you can edit.
- You have access to edit the planning sheet and its row model.

1. Open the planning sheet.
2. On the **Model** tab, select **Row Model**.

   [![Screenshot of the Model tab with the Row Model command selected.](../media/planning-row-model/how-to-rollup-aggregation/open-row-model.png)](../media/planning-row-model/how-to-rollup-aggregation/open-row-model.png#lightbox)
3. In **Row Model**, select **Manage Template** and choose the template you want to configure from the dropdown. In this example, select the **Operating Expenses** template.

   [![Screenshot of Row Model with the template controls and the existing row hierarchy.](../media/planning-row-model/how-to-rollup-aggregation/open-operating-expenses-template.png)](../media/planning-row-model/how-to-rollup-aggregation/open-operating-expenses-template.png#lightbox)
4. In the template editor, locate the **Rollup Aggregation** column. This column appears alongside the **Aggregation** column. Set the rollup aggregation for each applicable template row.

   [![Screenshot of the Operating Expenses template with the Rollup Aggregation column visible.](../media/planning-row-model/how-to-rollup-aggregation/view-rollup-aggregation-column.png)](../media/planning-row-model/how-to-rollup-aggregation/view-rollup-aggregation-column.png#lightbox)

   In this example, the **Salaries & Wages** row initially uses **Sum**.
5. Select the **Rollup Aggregation** value for the row that you want to configure, and choose an option from the list. The available options include **Sum**, **Subtract**, **Product**, **Divide**, **Minimum**, **Maximum**, **First**, **Last**, **Average**, **Visible Rounding**, and **Average Excluding Zero**.

   Choose the option that matches the required calculation for the row. For example, use **Sum** to add values across lower-level members, or **Maximum** to return the numerically highest value.

## View the effect of rollup aggregation

To understand how rollup aggregation affects the result, compare the same row at a higher hierarchy level before and after changing its setting.

1. Return to the planning sheet and select the edit icon next to the Pivot selector.

   [![Screenshot of the planning sheet with the Pivot selector edit icon highlighted.](../media/planning-row-model/how-to-rollup-aggregation/edit-pivot.png)](../media/planning-row-model/how-to-rollup-aggregation/edit-pivot.png#lightbox)
2. Select the **All** pivot to review the existing hierarchy view.

   [![Screenshot of the Pivot page with the All pivot selected.](../media/planning-row-model/how-to-rollup-aggregation/select-all-pivot.png)](../media/planning-row-model/how-to-rollup-aggregation/select-all-pivot.png#lightbox)
3. Select the **Organizational level** pivot. If it doesn't exist, [create and save a pivot view](../planning-how-to-pivot-data#create-and-use-pivot-views) with that name, placing **Organization** in **Row Pivot** and **Year** in **Column Pivot**. The template is anchored at the Department level, and this pivot displays the consolidated results at the Organization level.

   [![Screenshot of the Pivot page with the Organizational level pivot selected.](../media/planning-row-model/how-to-rollup-aggregation/select-organizational-level-pivot.png)](../media/planning-row-model/how-to-rollup-aggregation/select-organizational-level-pivot.png#lightbox)
4. Apply the pivot and note the values for **Salaries & Wages**. In the following example, the values are approximately -4.38 million for 2024, -4.61 million for 2025, and -4.79 million for 2026. These values reflect **Sum** across the applicable lower-level members.

   [![Screenshot of the planning sheet showing Salaries & Wages at the Organizational level before changing rollup aggregation.](../media/planning-row-model/how-to-rollup-aggregation/view-salaries-and-wages-before-change.png)](../media/planning-row-model/how-to-rollup-aggregation/view-salaries-and-wages-before-change.png#lightbox)
5. Return to **Model** > **Row Model** and open the **Operating Expenses** template. For **Salaries & Wages**, change **Rollup Aggregation** from **Sum** to **Maximum**. Save the planning sheet.

   [![Screenshot of the Operating Expenses template with Rollup Aggregation changed to Maximum for Salaries & Wages.](../media/planning-row-model/how-to-rollup-aggregation/set-rollup-aggregation-to-maximum.png)](../media/planning-row-model/how-to-rollup-aggregation/set-rollup-aggregation-to-maximum.png#lightbox)
6. Return to the planning sheet and review the same **Organizational level** pivot. The **Salaries & Wages** values change to approximately -38.68 thousand for 2024, -40.48 thousand for 2025, and -42.00 thousand for 2026. The result now reflects the maximum value across the lower-level members rather than their sum.

   [![Screenshot of the planning sheet showing the updated Salaries & Wages values after setting Rollup Aggregation to Maximum.](../media/planning-row-model/how-to-rollup-aggregation/view-salaries-and-wages-after-change.png)](../media/planning-row-model/how-to-rollup-aggregation/view-salaries-and-wages-after-change.png#lightbox)

## Understand aggregation and rollup aggregation

The two settings operate in different directions:

| Setting | What it aggregates | Example |
| --- | --- | --- |
| **Aggregation** | Values across the columns of the view. The columns usually represent time periods, such as months, quarters, and years, but they can also hold other dimensions. | Combines monthly values into a quarterly or yearly value, or combines the values of non-time columns, such as regions, into a total. |
| **Rollup Aggregation** | Values across the rows of the view. When the view is pivoted to a higher level of the row hierarchy, it combines the lower-level member rows into the level above. | Combines department-level salaries and wages into an organization-level value. |

The result depends on the selected rollup aggregation. For example:

- **Sum** adds the values from the applicable lower-level members.
- **Maximum** returns the numerically highest value from those members.

When values are negative, the maximum is the value closest to zero. For example, the maximum of -38,000 and -42,000 is -38,000. It isn't the value with the largest absolute amount.

Note

The template is anchored at the Department level in this example. When you pivot to the Organization level, the row's rollup aggregation determines how the department-level values are combined for the organization-level result.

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
