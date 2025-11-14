Pull Requests (PRs) are how we propose changes, review each other's work, and merge code into the main project.  
In our workflow, **you must create a Draft Pull Request (DPR) immediately after creating your branch**.

A DPR gives visibility to your work, allows peers to support you, and prevents last-minute surprises during review.

---

## 🎯 Why Draft Pull Requests Are Required  
- They show your in-progress work early.  
- Teammates can help if you're blocked or unsure.  
- It reduces merge conflicts by allowing early feedback.  
- It signals transparency and collaboration.  
- The PR template guides your work from the beginning.

> **You must make at least one commit before opening a DPR.**  
> Even an empty placeholder commit is fine (e.g., adding a comment or README note).

---

# Push/Pull Request Guidelines  
*(Adapted from the NSC Events project standards; unified for practicum use.)*

---

## 📏 PR Length  
Large pull requests slow down development and lead to poor-quality reviews.

- Smaller PRs = faster reviews, fewer conflicts.  
- Large PRs hide mistakes and increase the complexity of review.  
- If your issue feels too large, **ask the TPM or PM to break it down**.

---

## 🧩 Commit Standards  
- The project must remain functional at every commit (our CI/CD pipeline will check this).  
- Each commit should be focused and descriptive.  
- Avoid bundling multiple unrelated changes into one commit.

### Example commit breakdown (from [Medium article](https://oumaima-dahhoum.medium.com/how-to-create-a-good-pull-request-with-examples-and-templates-cfc92f2bb94e)):

Let's say you're developing a page that displays a list of articles that comes from an API.
Creating multiples commits can look like:
- Create articles page component  
- Create service to fetch articles from API  
- Create article card component + styling  
- Add tests for components and service

This makes it easy to review, debug, and track changes.

---

## 🏷️ PR Title Format  
Use this structure to keep titles organized:

<repo><sprint><issue>_<pr-or-issue-name>

### Example:
`nsc-events-android_2_5_landing-page`

This indicates:
- Repository: `nsc-events-android`
- Sprint: 2  
- Issue: 5  
- Name: landing page

---

## 📝 PR Description  
We use PR templates for consistency.  
**Please fill out all required sections.**

### Required fields:
- Clear description of what was built  
- “**Resolves <issue number>**”  
  - Example: `Resolves #5`  
  - This automatically closes the issue when merged  
- Testing instructions  
- Screenshots if UI changed  
- Mockups if available  
- Explanation of how the solution works  
- Notes on what parts of the project it affects

Linking issues to pull requests:  
https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue

---

# 🛠️ Creating a Pull Request  
From **GitHub (Web UI):**

1. Navigate to the main page of the repository.
2. In the **Branch** dropdown, select the branch with your commits.  
   <img width="388" height="371" alt="image" src="https://github.com/user-attachments/assets/79e306c2-01b5-4310-9f22-e79b7e837b0c" />
3. Click **Compare & pull request**.  
   <img width="547" height="49" alt="image" src="https://github.com/user-attachments/assets/cad49986-9f62-4456-aab7-e5491143076d" />
4. Confirm the **base branch** (usually `develop` or `main`) and **compare branch** (your feature branch).
5. Add your PR title and fill out the template.
6. To create a *regular* pull request, click **Create Pull Request**.
7. To create a **Draft Pull Request**, open the dropdown and select **Create Draft Pull Request**.

GitHub reference:  
https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request

---

## 📘 Additional Draft PR Resources  
GitHub’s announcement explaining draft PRs:  
https://github.blog/2019-02-14-introducing-draft-pull-requests/

---

# 💡 Best Practices  
- Open your Draft PR right after creating your branch.  
- Keep PRs small and focused.  
- Respond to review comments promptly and professionally.  
- Use screenshots when making UI changes.  
- Regularly pull latest `develop`/`main` into your feature branch.

---

# ⚠️ Common Mistakes to Avoid  
| Mistake | Why It Matters |
|--------|----------------|
| Creating PRs without linking an issue | Breaks traceability and auto-closing |
| Large PRs with many changes | Hard to review, increases risk |
| Vague PR descriptions | Slows review and causes confusion |
| Forgetting to switch DPR → PR when complete | Your work will not be reviewed |
| Not running the project before submitting | CI/CD failures delay review |

---

## 🔗 Next Step  
➡️ Proceed to: **[Commit Messages](Commit-Messages)**