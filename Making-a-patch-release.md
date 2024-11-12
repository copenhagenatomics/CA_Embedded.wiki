## When making a patch release for a board 

1. Checkout the latest commit/tag for the PCB version of the board that needs a patch. In the example below we want to make a patch update to the LightController board PCB V1.0

   _Command:_ `git checkout -b patch/board_to_be_patched Board-X.Y.Z`

   _Example:_ `git checkout -b patch/light_v1.0 LightController-2.5.0`

   **NOTE: The branch name should start with `patch/` so that future maintainers know not to delete the branch nor merge it.**

2. Make the updates needed.
3. Create a pull request with your updates. __Ignore any merge conflicts as you won't be merging to main!__ Ideally, convert it to a draft pull request, to ensure it isn't merged by mistake. Go through normal review process.
4. Once your PR is ready for release and upload to the blob storage:

   Update the workflow file `./github/workflows/stm32build.yml` to point to your `patch/` branch on push as shown below. 


| Normal    | Updated for patch |
| -------- | ------- |
| ![image](https://github.com/user-attachments/assets/43314a08-325b-4048-a868-0fc7ecc2a3f6) | ![image](https://github.com/user-attachments/assets/a7320039-7214-4cbb-9a32-3ef1d122edd9)  |


   Update the `bump_version_scheme` of the `release-on-push` action (both the dry-run and the one for release) from `minor` to `patch` as shown below.


| Normal    | Updated for patch |
| -------- | ------- |
| ![image](https://github.com/user-attachments/assets/d6151274-c94d-46a7-a41b-ee4c3b9c8dad) | ![image](https://github.com/user-attachments/assets/195c3722-f708-4dda-b6ad-3bdf3c234449)  |
  
5. Push the workflow changes to the branch and a github release and blob release will be made.
6. Revert the changes to `./github/workflows/stm32build.yml` and push it to the branch so that any new pushes won't create new releases.
7. Finally, close the pull request, but keep the branch alive to be used for any future patches.  