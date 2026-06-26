# Chart Selection Justification — Executive Sales Dashboard

---

## Chart 1: Sales Trend — Dual-Axis Line Chart

**Question answered:** How are monthly sales and profit changing over time, and do they move together?

**Why this chart type:** A line chart is the standard and most effective choice for showing continuous change over time. The human eye naturally follows a line and detects trends, peaks, and troughs far more easily than it would from bars or pie segments. A dual-axis configuration was chosen to overlay Sales and Profit on the same time axis, allowing leadership to immediately see whether profit tracks sales or diverges — which would signal margin compression.

**Fields used:**
- Columns: Order Date (continuous Month)
- Rows: Sales (left axis), Profit (right axis, dual axis)
- Color: Measure Names (blue = Profit, orange = Sales)

**Design principle applied:** Dual axis with synchronized scales avoids the misleading impression that profit is comparable in absolute size to sales. The two lines are color-differentiated to prevent confusion. Month-level granularity was chosen over year-level to reveal intra-year seasonality patterns.

**Mistake avoided:** Did not use a bar chart for time series — bars emphasize individual values over trend direction, making it harder to spot patterns. Did not aggregate to annual level, which would have hidden the monthly volatility that is a key business insight.

---

## Chart 2: Regional Performance — Filled Map (Choropleth)

**Question answered:** Which regions and states have the highest and lowest sales performance?

**Why this chart type:** A filled map (choropleth) is the most intuitive way to display geographically distributed data. Leadership can instantly locate high-performing and underperforming regions without reading axis labels or sorting through a table. The color gradient from red (low) to green (high) leverages the universal traffic-light convention that business audiences understand immediately.

**Fields used:**
- Geographic role: State (auto-generated Latitude/Longitude)
- Color: SUM(Sales) — diverging red-to-green palette
- Tooltip: SUM(Profit) for additional context on hover

**Design principle applied:** Diverging color scale with a meaningful midpoint makes underperforming regions (red) visually alarming and high-performing regions (green) clearly positive. This creates immediate visual hierarchy without requiring the viewer to read numbers.

**Mistake avoided:** Did not use a bar chart for regional comparison — while a bar chart would show exact values, it would lose the spatial/geographic context that makes regional patterns immediately obvious. Did not use a bubble map, which would have obscured smaller states behind larger bubbles.

---

## Chart 3: Category Profitability — Horizontal Bar Chart with Color Encoding

**Question answered:** Which product categories and sub-categories drive the most sales, and are they profitable?

**Why this chart type:** A horizontal bar chart is ideal for comparing named categories, especially when sub-category names are long enough to be truncated on a vertical bar chart. Nesting Sub-Category inside Category creates a natural hierarchy that lets leadership scan from broad category level down to specific sub-category performance in a single view.

**Fields used:**
- Rows: Category (outer), Sub-Category (inner/nested)
- Columns: SUM(Sales) — bar length
- Color: SUM(Profit) — diverging palette (red = low/negative profit, green = high profit)

**Design principle applied:** Encoding profit as color rather than a separate axis creates a two-dimensional insight in one chart — bar length tells the sales story, color tells the profitability story. This avoids the need for two separate charts and reduces dashboard clutter.

**Mistake avoided:** Did not use a pie chart or treemap, which would have made sub-category comparison difficult. Did not use a single color for all bars, which would have hidden the profitability dimension entirely. Avoided sorting by sub-category name alphabetically — instead kept Category grouping so the hierarchy is clear.

---

## Chart 4: Discount vs Profit — Scatter Plot with Trend Lines

**Question answered:** Is there a relationship between discount level and profit? Does this vary by category?

**Why this chart type:** A scatter plot is the correct and only appropriate chart for showing the relationship between two continuous variables (Discount and Profit). Trend lines added per category make the directional relationship explicit and statistically grounded. No other chart type can show correlation between two measures at the order level while also allowing category-level segmentation through color.

**Fields used:**
- Columns: Discount (continuous measure)
- Rows: Profit (continuous measure)
- Detail: Order ID (each dot = one order)
- Color: Category (Furniture = blue, Office Supplies = orange, Technology = red)
- Analytics: Linear trend line per category

**Design principle applied:** Color by Category allows three trend lines to be visible simultaneously, enabling comparison of discount sensitivity across categories without requiring three separate charts. Reduced mark opacity prevents overplotting in dense discount bands.

**Mistake avoided:** Did not use a bar chart (which cannot show correlation). Did not aggregate to category level averages (which would have hidden the order-level variance and made the relationship appear stronger than it is). Did not use a single trend line across all categories (which would have obscured the category-specific differences in discount sensitivity).

---

## Chart 5: Shipping Performance — Highlight Table

**Question answered:** Which shipping modes are associated with which delivery delay patterns, and how many orders fall into each combination?

**Why this chart type:** A highlight table (cross-tab with color) is the most efficient way to show the intersection of two categorical dimensions (Ship Mode and Shipping Delay Bucket) with a measure (order count). Leadership can scan rows and columns to immediately identify which combinations have the highest volume and whether faster shipping modes are actually delivering faster.

**Fields used:**
- Rows: Ship Mode
- Columns: Shipping Delay Bucket (calculated field)
- Color and Label: COUNT(Order ID)

**Design principle applied:** The Shipping Delay Bucket calculated field converts raw delivery days into business-meaningful groupings (Same/Next Day, 2–3 Days, 4–7 Days, 8+ Days), making the chart immediately interpretable without requiring the viewer to mentally categorize raw numbers.

**Mistake avoided:** Did not use a bar chart, which would have required either stacking or grouping and made the Ship Mode vs Delay Bucket intersection harder to read. Did not use raw Days to Ship as a continuous axis, which would have created an unreadable axis with too many values.

---

## Chart 6: Return Analysis — Horizontal Bar Chart with Color Intensity

**Question answered:** Which category and customer segment combinations have the highest return rates?

**Why this chart type:** A horizontal bar chart sorted by return rate immediately surfaces the highest-risk combinations. Nesting Customer Segment inside Category mirrors the structure used in Category Profitability, giving leadership a consistent mental model for reading hierarchical data across the dashboard. Color intensity (darker = higher return rate) adds a second visual cue that reinforces the bar length.

**Fields used:**
- Rows: Category (outer), Customer Segment (inner/nested)
- Columns: AGG(Return Rate) — calculated field
- Color: AGG(Return Rate) — sequential blue palette (light = low, dark = high)

**Design principle applied:** Using the same hierarchical row structure as Category Profitability creates visual consistency across the dashboard. Sequential single-hue color palette (blue) is appropriate here because return rate has no natural midpoint — any return is undesirable, so darker always means worse.

**Mistake avoided:** Did not display raw return counts — using rate (percentage of orders returned) normalizes for order volume differences across segments, making the comparison fair. Did not use a pie chart, which cannot show two-dimensional category-segment combinations.

---

## KPI Cards — Text Mark Sheets

**Question answered:** What is the overall business performance at a glance? (Total Sales, Profit Margin, Return Rate)

**Why this chart type:** KPI cards using large text marks are the standard executive dashboard convention for surfacing the three most important summary numbers at the top of a dashboard. They answer the "how are we doing overall?" question before the viewer engages with any detailed chart.

**Fields used:**
- Total Sales: SUM(Sales) formatted as currency
- Profit Margin: AGG(Profit Margin) formatted as percentage
- Return Rate: AGG(Return Rate) formatted as percentage

**Design principle applied:** Placed at the top of the dashboard in a horizontal row following the F-pattern of executive reading behavior — eyes scan left to right across the top before moving down. Three KPIs were chosen as the minimum meaningful set: one revenue metric (Sales), one efficiency metric (Margin), and one risk metric (Return Rate).

**Mistake avoided:** Did not include more than three KPIs at the top level — more than three creates cognitive overload and dilutes the "at a glance" purpose of KPI cards. Did not display raw profit in absolute terms as the top KPI — margin percentage is more actionable for leadership than an absolute profit number without context.
