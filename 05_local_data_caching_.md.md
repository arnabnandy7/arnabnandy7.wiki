# Chapter 5: Local Data Caching

Welcome back! In our last chapter, [Chapter 4: External Data Connectors](04_external_data_connectors_.md), we learned how our project acts like a smart "messenger," using tools like `curl` to fetch fresh information (like weather forecasts or fuel prices) from external services (APIs). These messengers bring back reports, usually in JSON format, full of dynamic data.

But here's a thought: what if one of our "smart robots" (scripts) needs the weather information, and then another script also needs the weather information a few minutes later, all within the same "update" cycle? Should both scripts go and ask the external weather API again?

### The Problem with Repeated Requests

Imagine our project is trying to update the `README.md` with lots of different weather details (current temperature, forecast, marine conditions, astronomy details). Each of these might require a slightly different request to the weather API. If every script that needs weather data makes its own separate call to the internet:

*   **It's slower:** Each call takes time, making the whole update process longer.
*   **It wastes resources:** We're asking for the same (or very similar) information multiple times.
*   **It hits API limits:** Many APIs have limits on how many times you can ask for data in a certain period. Too many requests can get our access blocked!

### Our Solution: Local Data Caching

This is where **Local Data Caching** comes to the rescue! Think of it like a temporary "notepad" or "clipboard" right inside our project's `tmp/` directory. Instead of making new trips to the internet every time a script needs a piece of information, our project first saves the important "reports" (the API responses) into simple JSON files locally.

**Our main goal in this chapter is to understand how our project temporarily stores fetched data in local files, so different scripts can easily share and reuse this data without hitting the internet repeatedly.**

### How Does it Work? The Core Idea

The magic of local data caching in our project revolves around a simple idea:

1.  **Fetch and Save Once:** An automated workflow (like the ones from [Chapter 3: Automated Workflows](03_automated_workflows_.md)) makes the initial request to an external API (using a connector like `curl`, as in [Chapter 4: External Data Connectors](04_external_data_connectors_.md)). Crucially, it saves the entire API response into a specific JSON file within the `tmp/` folder of our project.
2.  **Read from Local File:** Any *other* script that needs this data later on (within the same overall processing cycle) doesn't make a new API call. Instead, it simply opens and reads the data from the saved JSON file in the `tmp/` folder.

This approach ensures that we fetch data from the internet only once per processing cycle, saving time and API calls.

### Diving into Details: The `tmp/` Directory

The `arnabnandy7` project uses a special folder named `tmp/` (short for "temporary") at the root of the project. This is where all the raw JSON responses from external APIs are stored.

Let's look at some examples from the project's `tmp/` directory (you saw these in Chapter 4!):

```json
// Example: tmp/current_weather_response.json
{
  "location": {
    "name": "Calcutta",
    "country": "India"
  },
  "current": {
    "temp_c": 30.4,
    "condition": {
      "text": "Mist",
      "icon": "//cdn.weatherapi.com/weather/64x64/night/143.png"
    }
  }
}
```

```json
// Example: tmp/forecast_response.json
{
  "location": { "name": "Calcutta" },
  "current": { "temp_c": 30.4 },
  "forecast": {
    "forecastday": [
      {
        "date": "2025-10-25",
        "day": { "maxtemp_c": 32.8, "mintemp_c": 23.7 }
      }
    ]
  }
}
```

```json
// Example: tmp/humour_response.json
{"reason":"My life is a choose-your-own-adventure, and I flipped to the page where I say no."}
```
*`Simplified examples from tmp/ directory`*

Each of these JSON files holds the raw, unprocessed information fetched directly from an API. They are like pieces of paper on our project's temporary notepad.

### How to Use Local Data (The Use Case)

Let's say a script needs to display the *current temperature* and the *forecasted high temperature* for today in the `README.md`.

Instead of making two separate API calls (one for current, one for forecast), our project follows these steps:

1.  **First Fetch:** The `detailed_weather.yml` workflow (from [Chapter 4: External Data Connectors](04_external_data_connectors_.md)) runs on a schedule. It makes *one* call for current weather and saves it to `tmp/current_weather_response.json`. It makes *another* call for forecast weather and saves it to `tmp/forecast_response.json`.
    *This is the **caching** part – saving the raw data locally.*
2.  **Subsequent Use (Reading from Cache):** Later, when a script (e.g., `generate_weather_cards.sh`) runs to update the `README.md`, it doesn't call the WeatherAPI again. Instead, it reads directly from `tmp/current_weather_response.json` and `tmp/forecast_response.json` to get the temperatures.

Here's how a script might read from these cached files:

```bash
#!/usr/bin/env bash

# 1. Read the current weather data from the local cache file
CURRENT_WEATHER_DATA=$(cat tmp/current_weather_response.json)

# 2. Extract the current temperature using 'jq' (a tool for JSON data)
#    -r means "raw output" so we get just the number, not extra quotes.
CURRENT_TEMP=$(echo "${CURRENT_WEATHER_DATA}" | jq -r '.current.temp_c')

# 3. Read the forecast weather data from its local cache file
FORECAST_DATA=$(cat tmp/forecast_response.json)

# 4. Extract today's maximum temperature from the forecast data
MAX_TEMP=$(echo "${FORECAST_DATA}" | jq -r '.forecast.forecastday[0].day.maxtemp_c')

echo "Today's current temperature is: ${CURRENT_TEMP}°C"
echo "Today's forecasted high is: ${MAX_TEMP}°C"
```
*`scripts/generate_weather_cards.sh (Simplified Snippet - Reading from Cache)`*

**Explanation:**
*   `cat tmp/current_weather_response.json`: This command simply prints the entire content of the `current_weather_response.json` file.
*   `CURRENT_WEATHER_DATA=$(...)`: We capture the entire content into a variable.
*   `jq -r '.current.temp_c'`: This is a powerful tool (`jq`) that helps us quickly pick out specific pieces of information from a JSON file. Here, it asks for the `temp_c` value found inside the `current` section. `[0]` would mean the first item in a list (like the first day's forecast).
*   `CURRENT_TEMP=$(...)` and `MAX_TEMP=$(...)`: We capture the extracted values into variables.
*   The `echo` commands then print the temperatures that were read *from the local files*.

Notice that in this script, there's no `curl` command to fetch data from WeatherAPI. All the data is already available locally in the `tmp/` folder!

### Under the Hood: The Caching Process

Let's visualize how the external data is fetched, cached, and then used by other parts of the project:

```mermaid
sequenceDiagram
    participant GHA as GitHub Actions
    participant WorkflowA as Download Weather Workflow
    participant ScriptA as curl command
    participant ExternalAPI as WeatherAPI.com
    participant TmpFolder as tmp/
    participant WorkflowB as Update README Workflow
    participant ScriptB as Generate Weather Card Script

    GHA->>WorkflowA: Schedule triggers Workflow A
    WorkflowA->>ScriptA: Execute curl for current weather
    ScriptA->>ExternalAPI: Request current weather data
    ExternalAPI-->>ScriptA: Send JSON data
    ScriptA->>TmpFolder: Save current_weather_response.json
    Note over TmpFolder: Data is cached!
    WorkflowA->>ScriptA: Execute curl for forecast weather
    ScriptA->>ExternalAPI: Request forecast weather data
    ExternalAPI-->>ScriptA: Send JSON data
    ScriptA->>TmpFolder: Save forecast_response.json
    Note over TmpFolder: Data is cached!
    GHA->>WorkflowB: (Later) Schedule triggers Workflow B
    WorkflowB->>ScriptB: Run Generate Weather Card Script
    ScriptB->>TmpFolder: Read current_weather_response.json
    ScriptB->>TmpFolder: Read forecast_response.json
    Note over ScriptB: Process data from local files
    ScriptB->>WorkflowB: Provide processed data
    WorkflowB->>GHA: Update README.md
```

### Why Local Data Caching is Important

Local data caching is a simple yet powerful technique that offers several benefits:

| Benefit            | Description                                                                                                                                  |
| :----------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Efficiency**     | Avoids redundant network calls, speeding up operations. Multiple scripts can use the same data without refetching.                           |
| **Cost Savings**   | Reduces the number of requests to external APIs, which can save money if APIs charge per request.                                            |
| **Rate Limit Management** | Helps stay within API rate limits, preventing temporary blocks or service interruptions.                                           |
| **Reliability**    | If there's a temporary issue with an external API, the project can still attempt to use the *last cached data* (though our current setup overwrites the cache each run, more advanced caching can handle this). |
| **Simpler Scripts**| Individual scripts become simpler because they only need to know how to read from a local file, not how to make complex API requests.        |

In our project, the `tmp/` directory acts as this central, temporary storage point. Automated workflows ensure this cache is regularly refreshed (daily, hourly, etc.), so the data in `tmp/` is always reasonably fresh when other scripts need it to update the `README.md`.

### Conclusion

In this chapter, we explored **Local Data Caching**, understanding how our project temporarily stores fetched API responses in local JSON files within the `tmp/` directory. You learned that this acts like a temporary notepad, allowing different scripts to efficiently access and reuse fetched information without making repeated network calls. This saves time, resources, and helps manage API limits.

Now that our project knows how to fetch, store, and access external data efficiently, the next step is to make this data even more useful. In the next chapter, we'll dive into [Chapter 6: Data Transformation & Localization](06_data_transformation___localization_.md) to see how we can process this raw data into the exact format we need and even present it in different languages!

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/tmp/astronomy_response.json), [[2]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/tmp/current_weather_response.json), [[3]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/tmp/diesel_price.json), [[4]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/tmp/forecast_response.json), [[5]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/tmp/humour_response.json), [[6]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/tmp/marine_weather_response.json), [[7]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/tmp/petrol_price.json)</sup></sub>
