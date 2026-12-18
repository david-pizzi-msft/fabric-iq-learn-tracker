---
title: "Super filter: Add a play axis"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/intelligence-super-filter/how-to-add-play-axis](https://learn.microsoft.com/en-us/fabric/iq/plan/intelligence-super-filter/how-to-add-play-axis) · Last updated on **2026-12-17**

<!-- /meta -->
Documentation index: https://learn.microsoft.com/llms.txt

Table of contents 

Exit editor mode

---

Note

Access to this page requires authorization. You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Super filter: Add a play axis

Summarize this article for me

A play axis is an automated timeline or category player that cycles sequentially through data points. It dynamically updates connected visuals to animate trends and progressions over time.

When to use a play axis:

- Automated storytelling and presentations where metrics evolve across dates, quarters, or sequential categories.
- Observing longitudinal patterns, seasonal shifts, and step-by-step progressions without manually clicking through filters.

## Configure a play axis

Follow these steps to set up a play axis in your dashboard. Once added, you can use the playback controls to automatically cycle through your data or step forward and backward manually.

1. Add a **Super Filter** visual.
2. Assign a dimension field to the **Category** bucket.
3. In the **Super Filter** ribbon, select **Play Axis** from **Quick Mode**.
4. Go to **Super Filter** properties and set the **Axis Type** to **Progress Bar**.

   [![Screenshot of setting the axis type to progress bar from the properties side pane.](../media/intelligence-super-filter/how-to-add-play-axis/axis-type-progress-bar-properties.png)](../media/intelligence-super-filter/how-to-add-play-axis/axis-type-progress-bar-properties.png#lightbox)
5. In the **Style** tab, go to **Interaction States** to set the icon color.
6. In the **Toolbar** tab, set **Display Type** to **Fixed Toolbar** to show a title. Then customize the title text and background colors as needed.

   [![Screenshot of the fixed toolbar option and setting the text and background colors.](../media/intelligence-super-filter/how-to-add-play-axis/toolbar-settings-fixed-option.png)](../media/intelligence-super-filter/how-to-add-play-axis/toolbar-settings-fixed-option.png#lightbox)
7. Select the **Play** button to automatically step through each value in the sequence. Select **Pause** to stop on a specific data point.

   [![Animation showing how filter categories automatically change and the dashboard updates based on the category.](../media/intelligence-super-filter/how-to-add-play-axis/play-axis-category-change.gif)](../media/intelligence-super-filter/how-to-add-play-axis/play-axis-category-change.gif#lightbox)

## Play axis customizations

To customize playback speed, looping behavior, or control layout, go to the **Super Filter** ribbon, select **Properties** > **General** > **Global** for individual settings.

### Time delay

Specify the number of seconds the play axis pauses on each category before switching to the next item in the sequence.

Use this feature for:

- Shorter delays (1â2 seconds): Quickly scanning large datasets or long timelines to observe overarching trends.
- Longer delays (4â5+ seconds): Giving viewers sufficient time to read detailed numbers and visual updates during live presentations.

### Axis type

Choose the visual layout style for the play axis control from **Axis Type**:

- **Progress Bar**: Displays a continuous track that fills proportionally as playback advances through the sequence.
- **Label**: Shows a clean, compact display highlighting only the active category name alongside playback buttons.
- **Tabs**: Renders each category as an individual tab.
- **Tick**: Displays discrete tick marks along the track to represent individual steps in the timeline.

[![Screenshot of the different axis types and the axis type setting options.](../media/intelligence-super-filter/how-to-add-play-axis/axis-type-setting.png)](../media/intelligence-super-filter/how-to-add-play-axis/axis-type-setting.png#lightbox)

### **Loop**

Select the **Loop** option to continuously restart the sequence from the beginning once the play axis reaches the final data point. When disabled, playback stops automatically at the end of the timeline or category list.

### Auto start

When you enable **Auto Start**, the play axis automatically cycles through values when the report page loads.

Use this feature for:

- Live wallboard displays, kiosk dashboards, or executive monitoring screens that require hands-free operation.
- Presentations where immediate visual motion highlights key trends when you open a slide.

### Display stop button

Turn on **Display Stop Button** to add a stop control to the playback toolbar. Unlike Pause, which holds the play axis on the current category, selecting Stop halts playback and resets the selection back to the first item in the sequence.

[![Screenshot of the option to display a stop button on the play axis.](../media/intelligence-super-filter/how-to-add-play-axis/display-stop-button-play-axis.png)](../media/intelligence-super-filter/how-to-add-play-axis/display-stop-button-play-axis.png#lightbox)

### Cumulative selection

Turn on **Cumulative Selection** to retain previously played categories in the active filter selection as the play axis advances through the sequence, rather than filtering to only a single category at a time.

Use this feature for:

- Year-to-date (YTD) or running total analysis: Watching cumulative revenue, pipeline, or volume build up month over month.
- Sequential storytelling: Comparing how adding new regions, segments, or product lines progressively contributes to the overall total.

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
