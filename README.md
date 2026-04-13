# AI Setup Task Report

## 1. Introduction
This project demonstrates my ability to independently set up a development environment, explore unfamiliar tools, and solve technical issues using a modern AI-assisted workflow.

The goal of this task is not only to install and configure tools, but also to show how I learn new technologies in practice, troubleshoot problems systematically, and apply AI effectively with proper verification. These are core habits I consider essential for reliable software development.

## 2. Tools Used
- **Cursor IDE**  
  An AI-powered code editor that enhances development productivity by integrating AI directly into the coding workflow.

- **Claude Code (Extension)**  
  Used for reasoning, debugging, and understanding technical issues in a structured way.

- **Codex (Extension)**  
  Used for generating code suggestions and assisting with command-line operations.

- **GitHub**  
  Used for version control, repository management, and publishing this project publicly.

**Insight:**  
These tools together simulate a modern development workflow where AI acts as a co-pilot, helping developers move faster while still requiring critical thinking and validation.

## 3. Setup Process
I started by installing Cursor IDE and exploring its interface to understand the built-in AI development workflow. After that, I searched for and installed the required extensions, Claude Code and Codex, then verified that both were authenticated successfully so their features were fully available.

Next, I created a public GitHub repository and connected it to my local environment. I then opened the repository directly in Cursor so I could manage project files, source control actions, and documentation from one workspace.

Finally, I initialized this `README.md`, tracked all updates with Git, and prepared the repository for version control, publishing, and submission.

## 4. Challenges & Solutions
### Issue 1: Difficulty identifying the correct extension
- **Problem:** When searching for `Claude Code` in the extension marketplace, multiple similar results appeared, which caused confusion.
- **Solution:** I verified the correct extension by checking the publisher, description, and authentication requirement before installing.
- **Learning:** Always validate tools before installation instead of selecting the first search result.

### Issue 2: Git push error (`src refspec main does not match any`)
- **Problem:** I encountered an error when trying to push code to GitHub.
- **Cause:** The repository had no initial commit, so the `main` branch did not exist yet.
- **Solution:** I created the first commit, explicitly set the branch name, then pushed again.

```bash
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

- **Learning:** Git workflows require at least one commit before pushing; understanding the workflow matters more than memorizing commands.

### Issue 3: Confusion when opening the GitHub repository in Cursor
- **Problem:** I was initially unsure how to properly open and link the repository inside Cursor.
- **Solution:** I used Cursor's `Open Folder` option and selected the local repository directory.
- **Learning:** Many development tools rely on standard file-system workflows, so mastering fundamentals makes new tools easier to use.

## 5. How I Used AI
I used AI tools (Claude Code and Codex) as practical assistants during setup and troubleshooting. They helped me understand Git errors and their root causes, suggest command-line fixes, and cross-check whether my implementation steps were correct.

I did not rely on AI blindly. I verified each suggestion by checking official documentation, testing commands step by step, and confirming that I understood why each solution worked before applying it to the project workflow.

**Key Insight:**  
AI is most effective when used as a co-pilot, not as a replacement for technical understanding.

## 6. Key Learnings
- How to set up a modern AI-assisted development environment from scratch.
- How to troubleshoot Git-related issues by identifying root causes, not just applying quick fixes.
- How to evaluate and verify tools before using them in an actual workflow.
- How to integrate AI tools into day-to-day development effectively while maintaining human judgment and control.

## 7. Reflection / Judgment
This task reinforced an important principle: tools alone do not make a developer more effective; understanding when, why, and how to use them does.

AI tools like Claude Code and Codex can significantly accelerate development, but they still require human judgment to validate outputs, detect edge cases, and prevent incorrect assumptions from reaching production workflows.

I also realized that problem-solving ability and self-learning mindset are often more valuable than prior tool-specific knowledge when working with new technologies. What matters most is the ability to investigate issues, reason through trade-offs, and make accountable technical decisions.

## 8. Next Steps
In the next phase, I plan to build a small project using these tools to further demonstrate a practical AI-assisted development workflow.

This project will include writing code with AI assistance, debugging real-world issues, and documenting implementation decisions and trade-offs throughout the development process.

The objective is to evolve this setup task into a complete portfolio project that highlights both technical execution and structured problem-solving ability.
