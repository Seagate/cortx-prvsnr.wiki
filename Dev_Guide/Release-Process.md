# Contributor's workflow
1.  A developer should create a fork from https://github.com/Seagate/cortx-prvsnr, base branch **_pre-cortx-1.0_**
1.  All feature deliveries should be part of a new feature branch
1.  Create a PR with base branch as **_pre-cortx-1.0_**
    Maintain the PR by frequently rebasing/merging your code against the pre-cortx-1.0 branch

# Maintainer's Workflow
1.  Once PR has all the reviews cleared and the mandatory checks passed, merge the PR
1.  Create a PR against main branch
    ```
    git fetch origin
    git checkout -B main_<DDMMYY> origin/main
    git merge --ff-only origin/pre-cortx-1.0
    git push origin HEAD:main_<DDMMYY>
    ```
    Create a PR for branch **_main_<DDMMYY>_** against **_main_** branch  
    **NOTE**: Do not ever merge this PR  
1.  If the checks pass and you have 2 approvals proceed further, else check with **admin**
1.  On a local workspace manually merge the **_main_<DDMMYY>_** branch to **_main_** branch
    ```
    git fetch origin
    git checkout -B main origin/main
    git merge --ff-only origin/main_<DDMMYY>
    git push origin main
    
    # Delete the temporary branch
    git push origin :main_<DDMMYY>
    ```
    **NOTE**: Do not force push to main
1.  Follow the steps to merge to main branch for stable branch (only if the main CI-CD job for single-node deployment has cleared against main branch build)
