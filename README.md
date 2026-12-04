# GitHub Actions CI Failure Test

This folder contains a GitHub Actions workflow that intentionally fails.
It is useful for testing a CI/CD failure-diagnosis application.

## Add it to your repository

1. Extract this folder.
2. Copy the `.github` folder into the root of your GitHub repository.
   - If your repository already has `.github/workflows`, copy only `test-failure.yml`
     into that existing workflows folder.
3. Commit and push the file to the `main` branch.

## Run the workflow

1. Open your repository on GitHub.
2. Select the **Actions** tab.
3. Choose **CI Failure Test**.
4. If needed, select **Run workflow**.
5. Open the run and wait for it to finish.

## Expected result

The job named `intentional-failure` should fail at the
**Generate intentional error** step. The log contains:

- `ERROR: Simulated application test failure`
- `Root cause: This step exits with a non-zero status intentionally.`

Then use your CI/CD diagnosis application to fetch failed runs.

## Important

This failure is intentional and does not indicate a defect in your application.
Remove `.github/workflows/test-failure.yml` when you have finished testing.
