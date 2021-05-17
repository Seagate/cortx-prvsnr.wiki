# Contributor's workflow
1.  A developer should create a fork from https://github.com/Seagate/cortx-prvsnr, base branch **_pre-cortx-1.0_**
1.  All feature deliveries should be part of a new feature branch
1.  Create a PR with base branch as **_pre-cortx-1.0_**
    Maintain the PR by frequently rebasing/merging your code against the pre-cortx-1.0 branch

# Maintainer's Workflow
1.  Once PR on feature branch has all the reviews cleared and the mandatory checks passed, merge the PR
1.  Create a PR against main branch
    ```
    git fetch origin
    git checkout -B main origin/main
    git merge --ff-only origin/pre-cortx-1.0
    git push origin HEAD:main-candidate-<DDMMYY>
    ```
    Create a PR for branch **_main-candidate-<DDMMYY>_** against **_main_** branch  
    **NOTE**:
    -  Do not ever merge this PR.
    -  To ensure this, **set the PR to Draft**.  
        Setting the PR to Draft ensure no one can merge the PR over Web UI.  
        Also, it doesn't affect the merge process using local workspace as mentioned further.  
1.  If the checks pass and you have 2 approvals proceed further, else check with **admin**
1.  On a local workspace manually merge the **_main_<DDMMYY>_** branch to **_main_** branch
    ```
    git fetch origin
    git checkout -B main origin/main
    git merge --ff-only origin/main-candidate-<DDMMYY>
    git push origin main

    # Delete the temporary branch
    git push origin :main-candidate-<DDMMYY>
    ```
    **NOTE**: Do not force push to main branch  
1.  Create a PR against stable branch
    ```
    git fetch origin
    git checkout -B stable origin/stable
    git merge --ff-only origin/main
    git push origin HEAD:stable-candidate-<DDMMYY>
    ```
    Create a PR for branch **_stable-candidate-<DDMMYY>_** against **_stable_** branch  
        **NOTE**:
    -  Do not ever merge this PR.
    -  To ensure this, **set the PR to Draft**.  
        Setting the PR to Draft ensure no one can merge the PR over Web UI.  
        Also, it doesn't affect the merge process using local workspace as mentioned further.  
1.  If the checks pass and you have 2 approvals proceed further, else check with **admin**
1.  On a local workspace manually merge the **_stable-candidate-<DDMMYY>_** branch to **_stable_** branch
    ```
    git fetch origin
    git checkout -B stable origin/stable
    git merge --ff-only origin/stable-candidate-<DDMMYY>
    git push origin stable

    # Delete the temporary branch
    git push origin :stable-candidate-<DDMMYY>
    ```
    **NOTE**: Do not force push to stable branch  
