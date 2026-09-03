# Chapter 3: Automated Workflows

Welcome back! In [Chapter 1: Dynamic README Generation](01_dynamic_readme_generation_.md), we learned how to make our project's `README.md` file magically update itself. We saw how a "blueprint" (`README.md.template`) and "smart robots" (scripts) work together to fill in fresh information like fuel prices. Then, in [Chapter 2: Profile Content Management](02_profile_content_management_.md), we explored how to easily manage your personal profile details by separating content into a simple JSON file, which a web page then displays.

But wait, we've only talked about *how* to update the README and *what* content to manage. We haven't discussed *when* these "smart robots" should run. Do you have to remember to click a button every day to update your fuel prices or weather? That would be just as much work as doing it manually!

### The Problem with Manual Updates

Imagine having to:
*   Run a script every morning to update the date and weather in your `README.md`.
*   Manually execute another script every hour to get the latest crypto prices.
*   Remember to update your profile data JSON file, then trigger a build process for your website.

This would be tedious, easy to forget, and defeats the purpose of "dynamic" content! We need a way to make these tasks happen **automatically**, on their own schedule.

### Our Solution: Automated Workflows

This is where **Automated Workflows** come in! Think of them as your project's incredibly reliable, always-on "automatic task manager." These workflows are like setting up alarms and to-do lists for your project on GitHub itself.

**Our main goal in this chapter is to understand how we can set up our project to automatically run tasks (like updating the README or fetching data) without us having to lift a finger!**

### What are Automated Workflows?

Automated Workflows are sequences of tasks that are defined in special files within your GitHub project. These files live in a hidden folder called `.github/workflows`.

They work like this:

1.  **Define Tasks:** You write down a list of steps your project needs to do (e.g., "get latest weather," "update README," "save changes").
2.  **Set Triggers:** You tell GitHub *when* to do these tasks (e.g., "every hour," "once a day," "when new code is added").
3.  **GitHub Does the Work:** GitHub then takes care of running these tasks exactly when you've told it to, without any manual help from you.

These workflows ensure that dynamic content, like the weather in your `README.md` or updated fuel prices, stays fresh and current by coordinating all the necessary steps automatically.

The current repository has five workflows:

| Workflow | Schedule | Responsibility |
| :--- | :--- | :--- |
| `detailed_weather.yml` | Hourly at minute 25 | Cache current, marine, astronomy, and forecast JSON |
| `update-readme.yml` | Hourly at minute 20 | Rebuild the README and contribution quest log |
| `update-humour.yml` | Every three hours | Refresh the cached humorous response, with fallback handling |
| `download-fuel-price.yml` | Every 24 hours | Cache petrol and diesel prices |
| `contributor-graph.yml` | Every 24 hours | Regenerate light and dark Breakout SVGs |

Each workflow also supports `workflow_dispatch` for manual runs. Repository-writing jobs share the `profile-content-writes` concurrency group with `cancel-in-progress: false`, preventing them from writing at the same time.

### Key Parts of an Automated Workflow

An automated workflow file (which is written in a simple format called YAML) has a few main ingredients:

| Part          | What it is                                              | Analogy                                        |
| :------------ | :------------------------------------------------------ | :--------------------------------------------- |
| `name`        | A readable title for your workflow.                     | The name of your automatic "to-do list."       |
| `on`          | **The Trigger:** When should this workflow run?         | The alarm clock setting (e.g., "wake up at 7 AM"). |
| `jobs`        | A collection of tasks to be done.                       | The main parts of your "to-do list" (e.g., "Breakfast Prep," "Get Dressed"). |
| `runs-on`     | The type of computer GitHub should use to run the tasks.| The kitchen or bedroom where tasks are done.   |
| `steps`       | The individual commands or actions within a job.        | Each specific action (e.g., "make coffee," "toast bread"). |

### Our Use Case: Automating README Updates

Let's revisit our dynamic `README.md` from Chapter 1. We had a script (`generate_fuel_cards.sh`) that updated fuel prices. How do we make sure it runs regularly?

The answer is an Automated Workflow file named `.github/workflows/update-readme.yml`. This file tells GitHub: "Hey, run these steps every hour to keep the `README.md` updated!"

Here's a simplified look at how this workflow is set up:

```yaml
# File: .github/workflows/update-readme.yml
name: "Update Readme File" # 1. The name of our workflow

# 2. When should this workflow run?
on:
  schedule:
    # This means "Run at 20 minutes past every hour"
    - cron: '20 * * * *'
  # We can also trigger it manually if we want (for testing)
  workflow_dispatch:

jobs: # 3. What tasks should be done?
  update-readme: # Our first (and only) job for this example
    runs-on: ubuntu-latest # 4. Use a standard Linux computer

    steps: # 5. What are the individual steps?
      - uses: actions/checkout@v5 # Get all our project files

      - name: Generate README from template
        run: cp README.md.template README.md # Start with a fresh template

      - name: Generate fuel cards and update README
        run: ./scripts/generate_fuel_cards.sh # Run our fuel price script

      - name: Commit changes to GitHub
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add .
          git commit -m "update" || echo "No changes to commit"
          git push origin main
```
*`Simplified .github/workflows/update-readme.yml`*

**Let's break down this simplified workflow:**

*   `name: "Update Readme File"`: This is just a friendly name you see on GitHub for this workflow.
*   `on: schedule: - cron: '20 * * * *'`: This is the crucial trigger!
    *   `cron` is a special way to define schedules. `'20 * * * *'` means "at 20 minutes past the hour, every hour, every day, every month."
    *   This tells GitHub to automatically start this workflow hourly.
*   `workflow_dispatch:`: This is a handy addition that lets you manually click a button on GitHub to run the workflow anytime you want, which is great for testing!
*   `jobs: update-readme:`: We have one main job called `update-readme`.
*   `runs-on: ubuntu-latest`: GitHub will get a fresh, clean computer (running Ubuntu Linux) to perform these tasks.
*   `steps:`: This is the list of individual actions our workflow will take:
    *   `uses: actions/checkout@v5`: This step is essential! It tells GitHub to download all the files from your project (your code, scripts, templates) onto the temporary computer it's using.
    *   `name: Generate README from template` and `run: cp README.md.template README.md`: This copies the `README.md.template` blueprint to a new `README.md` file, clearing out any old data.
    *   `name: Generate fuel cards and update README` and `run: ./scripts/generate_fuel_cards.sh`: This executes our "smart robot" script from Chapter 1. It reads the cached fuel-price JSON and replaces the `[fuel_price]` placeholder.
    *   `name: Commit changes to GitHub` and the `run` commands: After the `README.md` is updated, these commands act like you saving and uploading the file.
        *   `git config user.name ...` and `git config user.email ...`: Sets up the "bot" identity for committing changes.
        *   `git add .`: Stages all changes.
        *   `git commit -m "update"`: Saves the changes with a message. `|| echo "No changes to commit"` means "if there's nothing to commit, just say so instead of failing."
        *   `git push origin main`: Uploads the updated `README.md` back to your GitHub repository.

### Visualizing the Automated Process

Here’s how GitHub automatically handles our README updates:

```mermaid
sequenceDiagram
    participant Time as Scheduled Time
    participant GHA as GitHub Actions
    participant Workflow as update-readme.yml
    participant Repo as Your GitHub Repository
    participant Script as generate_fuel_cards.sh
    participant Cache as Cached fuel JSON

    Time->>GHA: (Cron Schedule Trigger)
    Note over GHA: "Time to run 'Update Readme File' workflow!"
    GHA->>Workflow: Reads instructions from update-readme.yml
    Workflow->>GHA: "Checkout repository"
    GHA->>Repo: Downloads project files
    Workflow->>GHA: "Generate README from template"
    GHA->>Repo: Creates fresh README.md
    Workflow->>GHA: "Run fuel cards script"
    GHA->>Script: Executes generate_fuel_cards.sh
    Script->>Cache: Reads petrol and diesel prices
    Cache-->>Script: Returns Kolkata records
    Script->>Repo: Updates README.md with prices
    Workflow->>GHA: "Commit and Push changes"
    GHA->>Repo: Uploads updated README.md
    Repo-->>GHA: Updated!
    Note over GHA: Workflow finished successfully.
```

### Another Example: Automating Data Downloads

Automated Workflows aren't just for updating READMEs. They can also be used to automatically fetch data from external sources and save it directly into your repository. This is crucial for keeping local data (which we'll explore in [Chapter 5: Local Data Caching](05_local_data_caching_.md)) fresh.

For instance, the `arnabnandy7` project has a workflow called `Download Daily Fuel Price` (defined in `.github/workflows/download-fuel-price.yml`). Its job is to simply fetch the latest diesel and petrol prices from an API (a service on the internet) and save them into `.json` files in the `tmp/` folder.

Here's a simplified view:

```yaml
# File: .github/workflows/download-fuel-price.yml
name: Download Daily Fuel Price

on:
  schedule:
    - cron: "0 */24 * * *" # Run once every 24 hours (at midnight UTC)
  workflow_dispatch:

jobs:
  download-fuel-price:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - name: Fetch diesel fuel price API data
        run: |
          # This command fetches data from an API and saves it
          curl -X GET "https://fuel.indianapi.in/..." -o tmp/diesel_price.json

      - name: Fetch petrol fuel price API data
        run: |
          # This command fetches data from another API and saves it
          curl -X GET "https://fuel.indianapi.in/..." -o tmp/petrol_price.json

      - name: Commit all files
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add -A
          git commit -m "Update fuel price download" || echo "Nothing to commit"
          git push origin main
```
*`Simplified .github/workflows/download-fuel-price.yml`*

This workflow ensures that even the *raw data* that our scripts use is automatically downloaded and kept up-to-date in the repository, making the whole system truly dynamic and self-sustaining.

### Conclusion

In this chapter, you learned about **Automated Workflows**, the powerful "automatic task managers" that live within your GitHub project. You now understand how these workflows use `cron` schedules to trigger tasks, run scripts, and commit changes back to your repository, keeping your dynamic content (like the `README.md`) always fresh without any manual effort.

Now that we know *when* and *how* to run these automated tasks, let's dive into *where* the data for these tasks comes from. In the next chapter, we'll explore [Chapter 4: External Data Connectors](04_external_data_connectors_.md) to understand how our "smart robots" communicate with the outside world to fetch the latest information.

---

<sub><sup>**References**: [[1]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/.github/workflows/contributor-graph.yml), [[2]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/.github/workflows/detailed_weather.yml), [[3]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/.github/workflows/download-fuel-price.yml), [[4]](https://github.com/arnabnandy7/arnabnandy7/blob/5934c37181643c4f4a79536038b1fd127e751627/.github/workflows/update-readme.yml)</sup></sub>
