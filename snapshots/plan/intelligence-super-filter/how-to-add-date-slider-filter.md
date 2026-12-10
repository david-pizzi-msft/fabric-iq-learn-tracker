---
title: "Super Filter: Add a date slider"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/intelligence-super-filter/how-to-add-date-slider-filter](https://learn.microsoft.com/en-us/fabric/iq/plan/intelligence-super-filter/how-to-add-date-slider-filter) · Last updated on **2026-12-10**

<!-- /meta -->
You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Super Filter: Add a date slider

Summarize this article for me

A date slider is a dual-ended range slider that you can use to drag start and end handles across a timeline.

When to use a date slider:

- Quick, exploratory visual filtering across a continuous timeline.
- Adjust ranges dynamically to observe how metrics shift over smooth time intervals.

## Configure a date slider

Follow these steps to set up a date slider in your report. After you add it, you can adjust the start and end handles to dynamically filter data across your timeline.

1. Add a **Super Filter** visual to the canvas.
2. Assign a date field to the **Category** bucket. Select **More options** (...) and ensure that **Date** is selected. Don't select **Date Hierarchy**.
3. In the **Super Filter** ribbon, select **Date Slider** from **Quick Mode**.
4. Drag the handles to focus on a particular time period.

   [![Screenshot of dragging the handles to select a date range.](../media/intelligence-super-filter/how-to-add-date-slider-filter/super-filter-date-slider-drag-handles.png)](../media/intelligence-super-filter/how-to-add-date-slider-filter/super-filter-date-slider-drag-handles.png#lightbox)
5. Select the calendar icon to choose a date range or select from built-in options such as *Last Calendar Month*, *Next Quarter*, MTD/YTD/QTD, *Last Fiscal Year*, and more.

   [![Screenshot of using the calendar to select a date range and built-in options such as QTD and Last Fiscal Year.](../media/intelligence-super-filter/how-to-add-date-slider-filter/date-slider-calendar-selection.png)](../media/intelligence-super-filter/how-to-add-date-slider-filter/date-slider-calendar-selection.png#lightbox)

## Date slider customizations

To customize the sliderâs appearance, labels, date format, or maximum date, in the **Super Filter** ribbon, go to **Properties >** **General** > **Global** for individual settings.

### Default max date

Use **Default Max Date** to set the maximum end date that the slider shows:

- **Default**: Shows the full date range available in your dataset.
- **Today**: Sets the sliderâs maximum date to the current date. Even if your dataset contains future dates, the slider doesn't go beyond today.

[![Screenshot of the default maximum date setting with the Default and Today options.](../media/intelligence-super-filter/how-to-add-date-slider-filter/default-maximum-date-option.png)](../media/intelligence-super-filter/how-to-add-date-slider-filter/default-maximum-date-option.png#lightbox)

### Fixed label mode

When you turn on the **Fixed Label** toggle, the selected date values stay in a set location above the slider control. Labels display permanently at the top-left area above the slider, and a calendar icon appears beside the labels to open a date-picker modal.

Turn on this option for:

- Dashboards where users need a permanent, prominent display of the active date range.
- Form-based layouts where direct text entry or calendar pickers are preferred over dragging slider knobs.

[![Screenshot of the fixed label setting that displays the selected dates at the top of the slider.](../media/intelligence-super-filter/how-to-add-date-slider-filter/date-slider-fixed-label-enabled.png)](../media/intelligence-super-filter/how-to-add-date-slider-filter/date-slider-fixed-label-enabled.png#lightbox)

### Label inside marker mode

Turn on the **Label Inside Marker** toggle to embed the date values directly onto the movable slider handles for a compact, integrated look. The start and end dates appear directly inside the slider handles. As you drag the handles across the track, the text labels move with them.

Note

Only one label mode can be active at a time. Enabling **Label Inside Marker** automatically disables **Fixed Label**, and vice versa.

Turn on this option for:

- Compact dashboards or sidebars with limited vertical screen space.
- Interactive filtering where user attention is focused directly on sliding along the track.

[![Screenshot of the label inside marker setting with the selected dates displayed inside the slider handle.](../media/intelligence-super-filter/how-to-add-date-slider-filter/label-inside-marker-option.png)](../media/intelligence-super-filter/how-to-add-date-slider-filter/label-inside-marker-option.png#lightbox)

### Slider scale

The **Slider Scale** toggle adds a ruler-like track underneath the slider line, displaying tick marks to represent time increments (such as days, months, or years). To enable this option, in the Super Filter side pane, go to **General** > **Global** > **Slider Scale**.

Turn on this option for:

- Long date ranges: Helps users orient themselves when navigating multi-year or multi-month spans.
- Visual alignment: Ideal when users need to align slider handles to specific intervals without relying solely on numerical input boxes.

[![Screenshot of the Super Filter slider with Slider Scale enabled, showing a ruler track with tick marks under the slider.](../media/intelligence-super-filter/how-to-add-date-slider-filter/slider-scale-option.png)](../media/intelligence-super-filter/how-to-add-date-slider-filter/slider-scale-option.png#lightbox)

### Fixed interval

The **Fixed Interval** option locks your selected date window (for example, 30 days or 90 days) so you can slide the entire time frame forward or backward without changing its duration.

Instead of manually resetting both the start and end dates every time, the window stays the exact same size, making it easier to compare identical time blocks side by side (like comparing quarter-to-quarter or month-to-month).

To enable this option, in the Super Filter side pane, go to **General** > **Global** > **Fixed Interval**.

When you move the slider, the start and end dates change, but the configured interval, or the difference between start and end dates, remains constant.

[![Screenshot of the fixed interval setting enabled with an option to select the interval period in the slider.](../media/intelligence-super-filter/how-to-add-date-slider-filter/fixed-interval-option.png)](../media/intelligence-super-filter/how-to-add-date-slider-filter/fixed-interval-option.png#lightbox)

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
