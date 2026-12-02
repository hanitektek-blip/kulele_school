# Rollback Runbook: Kulele School Website

* **Objective:** Quickly undo a broken update
* **Estimated Time:** 2–3 minutes

## Step 1: Confirm the Issue
* Open the live website and verify what is broken
* Check the **Actions** tab in the repository

## Step 2: Open Commit History
* Go to the `kulele_school` repository
* Click the **clock icon with the commit count**

## Step 3: Identify the Last Good Version
* Review past commits from newest to oldest
* Click the commit right **before** the broken update

## Step 4: Revert the Bad Update
* Open the **bad commit** (usually the latest one)
* Click the **Revert** button (or click the **...** menu and select **Revert**)
* Click **Create pull request** > **Merge pull request** > **Confirm merge**

## Step 5: Verify the Rollback
* Wait **1–2 minutes** for GitHub Pages to rebuild
* Open `https://github.io` and press **Ctrl + Shift + R** (hard refresh) to confirm the fix
