# Chapter 6: Data Transformation & Localization

Welcome back! In our last chapter, [Chapter 5: Local Data Caching](05_local_data_caching_.md), we learned how our project efficiently stores raw information fetched from external services in local JSON files within the `tmp/` directory. This means our project always has the latest weather reports, fuel prices, and other data readily available.

But here's a common challenge: the data we get from these external services (APIs) is often in a very raw, technical format. It's great for computers, but not so much for humans reading a `README.md` file!

### The Problem: Raw Data Isn't Always Readable or Relevant

Imagine the weather API tells us the weather condition with a number like `1000`. What does `1000` mean? Or it gives us a date like `2025-10-25`. We might prefer `25/10/2025`. Also, what if we want to display the weather condition in a different language, like Bengali? The raw API only provides English text.

*   **Raw Data:** `{"condition": {"code": 1000, "text": "Sunny"}}`
*   **Desired Output (English):** "Sunny"
*   **Desired Output (Bengali):** "সূর্যোজ্জ্বল"

If we just dump this raw data into our `README.md`, it wouldn't be very helpful or user-friendly.

### Our Solution: Data Transformation & Localization

This is where **Data Transformation & Localization** comes in! This part of our project acts like a skilled translator and formatter. It takes the raw, technical data and turns it into something easy to understand, beautifully formatted, and even translated into local languages.

**Our main goal in this chapter is to understand how our project converts raw API numbers and text into human-readable descriptions, including different languages, before displaying them.**

### How Does it Work? The Core Idea

The process involves two main steps:

1.  **Data Transformation:** Changing the format or type of data. This could be:
    *   Turning a numerical code (like `1000`) into a word (like "Sunny").
    *   Reformatting a date or time.
    *   Calculating or combining different pieces of data.
2.  **Localization:** Adapting the content for a specific region or language. In our case, this means translating English weather descriptions into Bengali.

Our project uses two primary tools for this:

*   **`jq`:** A powerful command-line tool for easily extracting, filtering, and manipulating data within JSON files. It's like a super-smart search and edit tool for structured data.
*   **`sed`:** A stream editor, mainly used for simple text transformations and replacing specific patterns within files (as we saw in [Chapter 1: Dynamic README Generation](01_dynamic_readme_generation_.md)).

A key component for localization is a special lookup table file: `tmp/condition.json`.

### Diving into Details: The `condition.json` Lookup Table

When we fetch weather data from an API, it often provides a numerical code for the weather condition (e.g., `1000` for sunny, `1003` for partly cloudy). Instead of hardcoding what each number means, we use a separate JSON file, `tmp/condition.json`, as a lookup table.

This file lists each weather code and its corresponding human-readable description, including Bengali translations for both day and night conditions.

Here's a snippet from `tmp/condition.json`:

```json
[
  {
    "code": 1000,
    "day_text": "সূর্যোজ্জ্বল",
    "night_text": "পরিষ্কার"
  },
  {
    "code": 1003,
    "day_text": "অংশত মেঘলা",
    "night_text": "অংশত মেঘলা"
  }
]
```
*`tmp/condition.json (Simplified Snippet)`*

**Explanation:**
*   Each item in the list (`[]`) is an object (`{}`).
*   `"code": 1000`: This is the numerical code we get from the weather API.
*   `"day_text": "সূর্যোজ্জ্বল"`: This is the Bengali translation for "Sunny" during the day.
*   `"night_text": "পরিষ্কার"`: This is the Bengali translation for "Clear" during the night.

This file allows us to easily find the correct Bengali description by matching the weather code.

### The Use Case: Localizing Weather Condition

Let's say our `tmp/current_weather_response.json` (from [Chapter 5: Local Data Caching](05_local_data_caching_.md)) contains the following:

```json
{
  "current": {
    "is_day": 1,
    "condition": {
      "code": 1000,
      "text": "Sunny"
    }
  }
}
```
*`tmp/current_weather_response.json (Simplified)`*

Our goal is to display "সূর্যোজ্জ্বল" (Bengali for Sunny) in our `README.md`, replacing a placeholder like `[todays_condition_in_bengali]`.

Here's how our script achieves this:

#### Step 1: Extracting the Code

First, we need to get the `code` from the current weather data. We use `jq` for this:

```bash
# Get the full JSON content from the cached file
CURRENT_WEATHER_DATA=$(cat tmp/current_weather_response.json)

# Extract the weather condition code
COND_ID=$(echo "$CURRENT_WEATHER_DATA" | jq -r '.current.condition.code')
echo "Weather Code: $COND_ID"
# Output: Weather Code: 1000
```
*`Snippet for extracting code`*

**Explanation:**
*   `cat tmp/current_weather_response.json` reads the file.
*   `jq -r '.current.condition.code'` tells `jq` to go into the `current` section, then `condition`, then get the `code` value. The `-r` means "raw output" (just the number, no extra quotes).

#### Step 2: Determining Day or Night

The `condition.json` file has different texts for day (`day_text`) and night (`night_text`). The weather API tells us if it's currently day or night with `is_day`.

```bash
# Extract the 'is_day' value (1 for day, 0 for night)
ISDAY=$(echo "$CURRENT_WEATHER_DATA" | jq -r '.current.is_day')
echo "Is it day? $ISDAY"
# Output: Is it day? 1
```
*`Snippet for checking day/night`*

#### Step 3: Looking Up the Bengali Text (`jq` for Transformation & Localization)

Now, we use `jq` to search `tmp/condition.json` for the `COND_ID` and get the correct Bengali text based on `ISDAY`.

```bash
# Get Bengali text for day condition using the extracted code
BNG_DAY_TEXT=$(jq -r --argjson id "$COND_ID" \
  '.[] | select(.code == $id).day_text' tmp/condition.json)

# Get Bengali text for night condition
BNG_NIT_TEXT=$(jq -r --argjson id "$COND_ID" \
  '.[] | select(.code == $id).night_text' tmp/condition.json)

# Decide which one to use based on ISDAY
if [ "$ISDAY" -eq "1" ]; then
    FINAL_BENGALI_TEXT="$BNG_DAY_TEXT"
else
    FINAL_BENGALI_TEXT="$BNG_NIT_TEXT"
fi
echo "Localized Text: $FINAL_BENGALI_TEXT"
# Output: Localized Text: সূর্যোজ্জ্বল
```
*`Snippet for localization lookup`*

**Explanation:**
*   `jq -r --argjson id "$COND_ID" '.[] | select(.code == $id).day_text' tmp/condition.json`: This is a bit more complex, but here's the breakdown:
    *   `--argjson id "$COND_ID"`: This passes our `COND_ID` variable into `jq` so it can be used within the JSON query.
    *   `'.[]'`: This tells `jq` to look through each item in the main list of `condition.json`.
    *   `select(.code == $id)`: This filters the list, picking only the object where the `code` matches our `id`.
    *   `.day_text`: From the selected object, it extracts the value of `day_text`.
*   The `if` statement then simply chooses between `BNG_DAY_TEXT` and `BNG_NIT_TEXT` depending on whether it's daytime (`ISDAY` is 1) or nighttime.

#### Step 4: Updating the README (`sed` for Replacement)

Finally, we use `sed` to replace the placeholder in `README.md` with our localized text, similar to how we updated fuel prices in [Chapter 1: Dynamic README Generation](01_dynamic_readme_generation_.md).

```bash
# Replace the placeholder with the final Bengali text
sed -i "s#\[todays_condition_in_bengali\]#$FINAL_BENGALI_TEXT#g" README.md
echo "✅ README.md updated with Bengali weather condition!"
```
*`Snippet for sed replacement`*

### Under the Hood: The Transformation & Localization Process

This entire sequence of steps happens within one of our automated workflows, specifically `.github/workflows/update-readme.yml`.

```mermaid
sequenceDiagram
    participant GHA as GitHub Actions
    participant Workflow as update-readme.yml
    participant CurrentData as tmp/current_weather_response.json
    participant ConditionTable as tmp/condition.json
    participant README as README.md

    GHA->>Workflow: Run 'Update README' job
    Note over Workflow: Read raw weather data
    Workflow->>CurrentData: Get 'is_day' and 'condition.code'
    CurrentData-->>Workflow: is_day: 1, code: 1000
    Note over Workflow: Perform localization lookup
    Workflow->>ConditionTable: Find code 1000 (is_day=1)
    ConditionTable-->>Workflow: Return "সূর্যোজ্জ্বল"
    Note over Workflow: Update README placeholder
    Workflow->>README: Replace '[todays_condition_in_bengali]'
    README-->>Workflow: Placeholder replaced
    GHA->>README: Commit updated README.md
```

**Workflow Code Walkthrough (`.github/workflows/update-readme.yml`):**

The `Update Weather` step in the `update-readme.yml` workflow combines all these operations:

```yaml
# From .github/workflows/update-readme.yml
      - name: Update Weather
        run: |
          # ... (Date formatting and other extractions) ...

          # Extract weather code from current data (Step 1)
          COND_ID=$(jq -r '.current.condition.code' tmp/current_weather_response.json)
          
          # Extract is_day (Step 2)
          ISDAY=$(jq -r '.current.is_day' tmp/current_weather_response.json)

          # Get Bengali day/night text from lookup table (Step 3)
          BNG_DAY_TEXT=$(jq -r --argjson id "$COND_ID" '.[] | select(.code == $id).day_text' tmp/condition.json)
          BNG_NIT_TEXT=$(jq -r --argjson id "$COND_ID" '.[] | select(.code == $id).night_text' tmp/condition.json)
          
          # Replace placeholder based on day/night (Step 4)
          if [ "$ISDAY" -eq "1" ]; then
              sed -i "s#\[todays_condition_in_bengali\]#$BNG_DAY_TEXT#g" README.md
          else
              sed -i "s#\[todays_condition_in_bengali\]#$BNG_NIT_TEXT#g" README.md
          fi

          # ... (Other transformations like AQI, hourly forecast table, etc.) ...
```
*`Simplified snippet from .github/workflows/update-readme.yml`*

This is just one example. Many other transformations occur in this same workflow:

| Data Type           | Transformation Example                                   | Tool Used |
| :------------------ | :------------------------------------------------------- | :-------- |
| **Date**            | `$(date +"%d/%m/%Y")` to format current date.           | `date`    |
| **AQI Code**        | `1` (Good) to "Good", `2` (Moderate) to "Moderate" via `case` statement. | `bash case` |
| **Fuel Price Change** | `+0.50` to `🔺`, `-0.25` to `🔻`, `0.00` to `➖` using a `decorate` function. | `bash function` |
| **Hourly Forecast** | Multiple raw JSON fields combined into a Markdown table row. | `jq` & `bash loop` |
| **Moon Phase**      | Direct string extraction and inclusion in a formatted dashboard string. | `jq` & `bash` |

### Benefits of Data Transformation & Localization

| Benefit              | Description                                                                     |
| :------------------- | :------------------------------------------------------------------------------ |
| **User-Friendliness**| Presents information in a clear, understandable way for humans.                   |
| **Relevance**        | Delivers content in the user's preferred language or format.                      |
| **Flexibility**      | Easy to add new languages or change display formats by updating lookup tables or scripts. |
| **Consistency**      | Ensures data is always displayed uniformly across the project.                    |
| **Readability**      | Avoids cluttering the `README.md` with raw, unprocessed data.                   |

By leveraging tools like `jq` and `sed` along with lookup tables like `tmp/condition.json`, our project effectively bridges the gap between raw machine data and meaningful human information.

### Conclusion

In this chapter, we explored **Data Transformation & Localization**, understanding how our project takes raw data from external APIs and makes it user-friendly and culturally relevant. You learned how `jq` is used for powerful JSON extraction and lookup (especially with `tmp/condition.json` for localization), and how `sed` then places this transformed data into our `README.md`. This ensures that information like weather conditions is not just current, but also easy to understand and available in languages like Bengali.

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/.github/workflows/update-readme.yml), [[2]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/scripts/generate_fuel_cards.sh), [[3]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/tmp/condition.json)</sup></sub>
