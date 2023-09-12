# 💾 Saving and Uploading Code

Once you have made changes to the code, please follow the instructions below to upload them, ensuring you [build the code first to check there are no syntax errors](https://github.com/Brighton-FTC/2024/wiki/Editing-code-in-a-nutshell#testing-code). Make sure you have [joined the GitHub organisation](https://github.com/Brighton-FTC/2024/wiki/Joining-on-GitHub) and [set up the development environment](https://github.com/Brighton-FTC/2024/wiki/Setting-Up-The-Development-Environment). 

1. Open **GitHub Desktop**, and **Fetch origin** in the top bar.
> ![image](https://user-images.githubusercontent.com/69071853/202842193-25b0b219-6f70-4cca-bb9d-6fea1b761342.png)

2. Once this has been completed, **Pull** the changes that others have made if this shows.
> ![image](https://user-images.githubusercontent.com/69071853/202842238-9beff2cf-f9b3-45f1-a200-8178ade04e08.png)

3. After you have **made changes** to the code, they will show up on the right-hand-side of the screen. Add a title and description for your change, and click **Commit to `main`**.
> ![image](https://user-images.githubusercontent.com/69071853/202842988-4dfd1ca1-7599-447a-9802-a166c9445d5f.png)

4. Click **Push origin** to upload your changes.
> ![image](https://user-images.githubusercontent.com/69071853/202843163-8fa562f8-d7e3-47d1-a774-b68691349a04.png)

---
<details><summary>⚠️ You might get a <b>"merge conflict" screen</b> if multiple team members have edited the same code and Git does not know how to merge their changes. If so, please <b>click here</b>.</summary>

|GitHub Desktop (Before)|Android Studio (Before)|Android Studio (After)|GitHub Desktop (After)|
|---|---|---|---|
|![image](https://github.com/Brighton-FTC/2024/assets/69071853/f29e1d99-dfa0-4227-ad73-0a4d80501601)|![image](https://github.com/Brighton-FTC/2024/assets/69071853/e303c97c-fed3-4e13-8c29-0fdece4c2743)|![image](https://github.com/Brighton-FTC/2024/assets/69071853/1c3d8bbb-fb47-41d7-ab59-a9ac5a60c0af)|![image](https://github.com/Brighton-FTC/2024/assets/69071853/525a2771-43e4-44d5-8f30-a836edf6d4bb)|

1. Open the project in Android Studio.
2. Navigate to the files GitHub Desktop mentions as conflicted (here, `README.md`, but unlikely to be this for you).
For each file, part(s) of the code will have changed to (Maybe find it with `Ctrl+F`):
```
<<<<<<< HEAD
(One version of the code is here.)
=======
(Another version of the code is here.)
>>>>>>> (Something like) c6a5a47039c43cc2d0f6d3d0c9ee1cfbdd0bcb24
```
4. Choose one version to keep from each block like this, by removing all of the added text except for one version of the code (line 2 only or line 4 only in this example).
5. Repeat this for each block - there may be more than one per file.
6. Try [building the code](https://github.com/Brighton-FTC/2024/wiki/Editing-code-in-a-nutshell#testing-code) to check there are no errors.
7. Open GitHub Desktop again, click the "Continue merge" button that should appear, and click "Push origin" again.

</details>

---

5. You should see your changes ("commits") here:
> https://github.com/Brighton-FTC/2024/commits
