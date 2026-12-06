---
title: "Configure driver-based planning"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/planning-how-to-configure-driver-based-planning](https://learn.microsoft.com/en-us/fabric/iq/plan/planning-how-to-configure-driver-based-planning) · Last updated on **2026-12-06**

<!-- /meta -->
You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Configure driver-based planning

Summarize this article for me

Driver-based planning lets you calculate target row values using other rows, historical data, and planning assumptions. In Fabric plan, you can configure drivers to derive target values using defined calculations. Using driver-based planning, you can also distribute a total value across planning periods.

This article explains how to configure driver-based planning, explaining the driver and distribution modes using a simple financial planning example.

Note

To learn more on the concept of driver-based planning in plan, see [Driver-based planning](planning-concept-driver-based-planning).

In this example, you configure the following scenarios:

1. **Revenue forecast:** Forecast 2027 revenue as 1.1 times previous-year revenue (a 10% increase).
2. **Commercial OpEx:** Budget commercial operating expenses at 10% of projected revenue.
3. **Product and R&D budget distribution:** Allocate the annual product and R&D budget across quarters based on the quarterly revenue distribution.

## Prerequisites

Driver-based planning is supported only with the native planning engine. [Enable OneLake storage](onelake-enablement-tenant-setting#enable-onelake-storage-for-new-plan-items) to use driver-based planning.

## Configure driver inputs

1. Create a planning sheet by assigning the required dimensions and measures from the semantic model.

   Consider the following planning sheet with the **Account Hierarchy** (*Account Level 0* to *Account Level 3*) as the row dimension, **Year** and **Quarter** in the **Columns** field, and **Amount** in the **Values** field. The planning sheet displays financial data for 2024, 2025 and 2026, organized by account hierarchy.

   [![Screenshot of a planning sheet with Account Level 0â3 rows, Year and Quarter columns, and Sum of Amount values for 2024 to 2026.](media/planning-how-to-configure-driver-based-planning/create-planning-sheet.png)](media/planning-how-to-configure-driver-based-planning/create-planning-sheet.png#lightbox)
2. Create and configure a simple profit and loss [row model](https://docs.fabricplan.com/planning-sheets/how-tos/measure-and-row-based-planning/row-based-modeling/create-a-row-model.md#configure-the-row-model) using these rows. The model is configured to calculate the operating profit: `Operating Profit=Total Income-Total Costs` .

   [![Screenshot of a row model in a planning sheet showing Operating Profit, Total Income, and Total Costs rows with Sum of Amount for 2025 and 2026 quarters.](media/planning-how-to-configure-driver-based-planning/created-row-model.png)](media/planning-how-to-configure-driver-based-planning/created-row-model.png#lightbox)
3. [Create forecast measures on the row model](https://docs.fabricplan.com/planning-sheets/how-tos/measure-and-row-based-planning/row-based-modeling/create-forecasts-using-row-model.md) to prepare your budget for *2027*.

   [![Screenshot of a planning sheet with the Forecast button highlighted and 2027 Qtr 1 to Qtr 4 Forecast columns added to the row model.](media/planning-how-to-configure-driver-based-planning/added-forecast-measures.png)](media/planning-how-to-configure-driver-based-planning/added-forecast-measures.png#lightbox)

## Example 1: Forecast revenue using previous-year revenue

Use **Driver** mode to reference historical values and apply forecasting assumptions. In this example, configure forecast revenue to be 1.1 times previous-year revenue.

1. Select *Revenue* as the target row and then select **Set Driver** under the **Model** ribbon.

   [![Screenshot of a planning sheet with the Revenue row selected and the Set Driver button highlighted in the Model ribbon.](media/planning-how-to-configure-driver-based-planning/set-driver-example-one.png)](media/planning-how-to-configure-driver-based-planning/set-driver-example-one.png#lightbox)
2. In the **Set Driver** side pane, configure the following:

   - **Select Measure**: Select *Forecast* measure, which is the target measure.
   - **Mode**: Select **Driver**.
   - **Driver Measure**: Select *Sum of Amount*.
   - **Driver Row**: Select *Revenue.*

   Note

   Select the **Driver Measure** before selecting the **Driver Row**. Because *Revenue* is both the source and target row, and you want to retrieve historical values from the same row, selecting the measure first makes the *Revenue* row available for selection as the driver row.

   [![Screenshot of Set Driver settings using Revenue as the driver row, Sum of Amount as driver measure, and a Prior Period 1Y offset.](media/planning-how-to-configure-driver-based-planning/configure-driver-with-offset.png)](media/planning-how-to-configure-driver-based-planning/configure-driver-with-offset.png#lightbox)
3. To refer to previous year value, select **Prior Period** in **Preset** and select **1Y** to go back in the **Offset** section.
4. Use the **Multiply** operation with **Constant** operand.
5. Select **Create**.

   [![Screenshot of Set Driver pane with Calculation section highlighted, showing Multiply operation and Constant operand selected.](media/planning-how-to-configure-driver-based-planning/multiply-constant.png)](media/planning-how-to-configure-driver-based-planning/multiply-constant.png#lightbox)

   Plan inserts an **Inputs** column for you to enter the constant value and derive the outputs in the target row and measure. The following image illustrates the driver operation:

   `2027 Revenue= 2026 Revenue x constant value you enter`

   [![Screenshot of Plan grid with a highlighted Inputs column showing the Revenue row's Forecast driver set to This row, Sum of Amount, â1Y, with an empty constant box.](media/planning-how-to-configure-driver-based-planning/inputs-column-inserted.png)](media/planning-how-to-configure-driver-based-planning/inputs-column-inserted.png#lightbox)
6. Enter 1.10 in the constant box to get a 10% increase in revenue. Plan retrieves the previous year's revenue using the offset and multiplies it by 1.10 to calculate the forecast.

   [![Screenshot of Plan grid with 1.10 entered as the Revenue constant, showing 2027 Forecast of 6,603.62 calculated from 2026 Revenue of 6,003.29.](media/planning-how-to-configure-driver-based-planning/revenue-forecasted-driver.png)](media/planning-how-to-configure-driver-based-planning/revenue-forecasted-driver.png#lightbox)
7. Further, you can distribute the forecasted revenue to its child rows by weights based on *2026 Revenue*.

   [![Screenshot of Plan grid with a highlighted distribution icon next to the 2026 Revenue Forecast cell, showing 2027 Revenue of 6,603.62 distributed to child rows.](media/planning-how-to-configure-driver-based-planning/distribute-forecasted-revenue.png)](media/planning-how-to-configure-driver-based-planning/distribute-forecasted-revenue.png#lightbox)

## Offset

Plan provides several **offset options** that let you retrieve and summarize values from previous or other periods. You can use predefined options, such as **Rolling Total** and **Rolling Average**, to calculate values over a specified window of periods. You can also select **Custom** to define the offset duration, range, period, and summarization method.

For example, configure a custom offset with the following settings:

| Setting | Value | Description |
| --- | --- | --- |
| Duration | 1 | Look back by one quarter. |
| Range | 2 | Consider a window of two quarters. |
| Period | Quarter | Apply the offset at the quarterly level. |
| Summarization | Average | Calculate the average of the values in the selected window. |

With this configuration, Plan retrieves the values for the two-quarter window ending one quarter before the current quarter and calculates their average. You can also choose other summarization methods, such as **Sum**, **Lowest**, or **Highest**, depending on your planning requirements. Period can also be configured as *Month* or *Year*.

## Calculation

In addition to multiplication, you can choose other calculation operations, such as **Addition**, **Subtraction**, **Division**, and **Percentage**, to derive target row values.

You can also configure the operand as **Value by period** instead of a constant. This lets you specify different operand values for individual quarters or months across the planning period, rather than applying the same constant to every period. For example, you can apply different growth rates or expense percentages for each quarter.

## Example 2: Calculate the commercial op-ex budget as 10% of revenue

In this example, you configure *Commercial OpEx* as the target row and *Revenue* as its driver row. Set the percentage calculation to multiply *Revenue* by 10%.

1. Select *Commercial Opex* row and then select **Set Driver** from the **Model** ribbon.
2. In the side pane, configure the following:

   - **Select Measure**: Forecast (target measure)
   - **Mode**: Driver
   - **Driver Row**: Revenue
   - **Driver Measure**: Forecast (projected revenue)
3. Under **Calculation**, configure the following options:

   - **Operation:** Select **Percentage**.
   - **Operand:** Select **Constant**.
4. Review the configuration and select **Create**.

   [![Screenshot of the Set Driver pane configuring Commercial Opex with Revenue as the driver row and a Percentage calculation, with the Create button highlighted.](media/planning-how-to-configure-driver-based-planning/create-opex-target-with-revenue-driver.png)](media/planning-how-to-configure-driver-based-planning/create-opex-target-with-revenue-driver.png#lightbox)
5. In the **Inputs** column, enter 10 to calculate commercial operating expenses as 10% of projected revenue.

   [![Screenshot of a forecast report where entering 10 in the Commercial Opex input calculates 2027 expenses as 10% of projected revenue.](media/planning-how-to-configure-driver-based-planning/calculate-opex.png)](media/planning-how-to-configure-driver-based-planning/calculate-opex.png#lightbox)

## Configure Distribution mode

Use Distribution mode when you have a total value that you want to allocate across planning periods. You can distribute the value equally or use another row as the basis for determining the proportion allocated to each period.

## Example 3: Distribute the product and R&D budget based on revenue

In this example, distribute the annual product and R&D budget across four quarters based on the quarterly revenue distribution.

1. Select *Product & R&D Opex* row and then select **Set Driver**.
2. In the side pane, configure the following:

   - **Select Measure**: Forecast
   - **Mode**: **Distribution**
   - **Distribute**: By Row
   - **Distributor Row**: Revenue
3. Optionally, you can configure an offset, if needed.
4. Select **Create**.

   [![Screenshot of the Set Driver pane with Distribution mode selected, By Row distribution, Revenue as distributor row, and the Create button highlighted.](media/planning-how-to-configure-driver-based-planning/configure-distribution-mode.png)](media/planning-how-to-configure-driver-based-planning/configure-distribution-mode.png#lightbox)
5. Assume the annual product and R&D budget is 700 million. Enter 700000000 in the **Inputs** column's operand box. Plan distributes the annual budget across quarters based on each quarter's proportion of total revenue.

   [![Screenshot of Planner Forecast grid where the annual Product & R&D Opex value of 700000000 is distributed across child columns by the Revenue row.](media/planning-how-to-configure-driver-based-planning/annual-value-distributed.png)](media/planning-how-to-configure-driver-based-planning/annual-value-distributed.png#lightbox)

## Use equal distribution

You can also distribute a total value equally across periods without using another row as the distribution basis.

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
