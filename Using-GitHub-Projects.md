# ☑️ Using GitHub Projects
> We use GitHub Projects ([GitHub's description](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects); [our project](https://github.com/orgs/Brighton-FTC/projects/3)) to organise programming tasks. It can be found as the first item in the Projects tab at the top of the repository / wiki. Here's how to use it for the FTC:

* [🎥 Alternatively, please see this video. (It also includes **branches and merging, which we aren't using this year**.)](https://brightoncollege.sharepoint.com/:v:/r/sites/RoboticsClub479/Shared%20Documents/Programmers%20General/Electronics%20and%20coding%20presentations/04_GitHubProjectsAndPullRequests.mp4?csf=1&web=1&e=3RqJaq)

## Important: Labels
Each task is given one or more **labels**, and these are custom categories making it clear how you should implement the code to avoid collaboration merge conflicts. Please see the descriptions below, or click on the "Click for label meanings" task in the project:

Label|Meaning
---|---
🤖 `ftc-autonomous` | Code to be run in the autonomous period (no human interaction)
🎮 `ftc-drivercontrolled` | Code to be run in the driver-controlled (AKA TeleOp[erated]) period (human with gamepad)
📦 `ftc-component` | Code to be written as a separate component Java class in the `components` folder
🚪 `ftc-opmode` | Code to be written as an OpMode (code entrypoint) - pay attention to whether it is an Autonomous or TeleOp OpMode.

## Creating a task

This task could be a bug you found in the production code while testing, or a feature that needs to be created.

1. Click the `+` button to create a task

In the `Board` view|In the `Table` view
---|---
![image](https://user-images.githubusercontent.com/69071853/213863135-0a604ecd-8959-46df-931d-c589316bd13f.png)|![image](https://user-images.githubusercontent.com/69071853/213863103-e58a4ee7-37aa-4518-893a-f27c3682b344.png)

2. Type a name for the task, and press `Enter`.
3. Click the name of the draft task created.
![image](https://user-images.githubusercontent.com/69071853/213863171-ac0f33ec-b2a3-4466-8702-bb66b9bf0773.png)
4. Click `Edit`.
![image](https://user-images.githubusercontent.com/69071853/213863202-f17e6f19-5f66-4540-8aa5-424321c8ca4a.png)
5. Write a description. You can `Ctrl+V` any images to upload them, then click `Update comment`.
![image](https://user-images.githubusercontent.com/69071853/213863262-38556a72-be43-4d3c-9658-1e6c4a17e139.png)
6. You can repeat steps 4-5 in the future to add any more details.
7. Click `Convert to Issue` on the right, and select `2024`.
![image](https://user-images.githubusercontent.com/69071853/213863294-c2077fd7-cda3-428a-9f0b-77bbc8bbdb51.png)
8. Click the button next to `Labels` and select labels as given above.
9. Do the same for `Assignees`, for whoever the task is for, if it has been agreed.

8|9
---|---
![image](https://user-images.githubusercontent.com/69071853/213863324-65870618-c9b3-4468-b578-e37bed5144c9.png)|![image](https://user-images.githubusercontent.com/69071853/213863352-06addcb1-f660-43c3-a964-a69248567223.png)

## Changing the status of Tasks
1. Enter the `Board` view.
2. Click-and-Drag the task to the correct column.
3. The rest is automated!