# Contributor's workflow
1.  A developer should create a fork from https://github.com/Seagate/cortx-prvsnr, base branch **_pre-cortx-1.0_**
1.  All feature deliveries should be part of a new feature branch
1.  Create a PR with base branch as **_pre-cortx-1.0_**
    Maintain the PR by frequently rebasing/merging your code against the pre-cortx-1.0 branch

# Maintainer's Workflow
1.  Once PR has all the reviews cleared and the mandatory checks passed, merge the PR
1.  On a local workspace manually merge the **_pre-cortx-1.0_** branch to **_main_** branch
    ```
    git fetch origin
    git checkout -B main origin/main
    git merge --ff-only origin/pre-cortx-1.0
    git push origin main
    ```
    **NOTE**: Do not force push to main
1.  Follow the steps to merge to main branch for stable branch (only if the main CI-CD job for single-node deployment has cleared against main branch build)

