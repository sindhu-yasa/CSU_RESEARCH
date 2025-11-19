# Unity Project – Team Version Control Guide

This project uses **Git + Git LFS** for version control.
All team members must follow these steps to avoid broken assets, merge conflicts, or unusable scenes.

---

## 🧩 1. Required Setup (EVERY Team Member)

### Install Git

Download: [https://git-scm.com/downloads](https://git-scm.com/downloads)
Check:

```bash
git --version
```

### Install Git LFS

Download: [https://git-lfs.github.com/](https://git-lfs.github.com/)
Then run (once):

```bash
git lfs install
```

---

## 🧩 2. Unity Project Settings (Already Configured in the Repo)

Please ensure these are always set:

| Setting                  | Value                                    |
| ------------------------ | ---------------------------------------- |
| **Version Control Mode** | Visible Meta Files                       |
| **Asset Serialization**  | Force Text                               |
| **.meta Files**          | Must exist (Unity handles automatically) |

These settings ensure files can be tracked and minimize merge conflicts.

---

## 🧩 3. How to Clone the Project (VERY IMPORTANT)

Before cloning:

```bash
git lfs install
```

Then clone normally:

```bash
git clone https://github.com/____/____.git
cd project-folder
```

Open the project via **Unity Hub → Add Project from Disk**.

If you see *.psd, *.fbx, *.unity* files with only a few bytes →
❌ You forgot `git lfs install`
Delete folder → reinstall LFS → clone again.

---

## 🧩 4. Daily Team Workflow

### BEFORE working:

```bash
git pull
```

### WHILE working in Unity:

* Save scenes frequently
* Avoid two people editing the same scene/prefab
* Prefer creating new scenes or separate prefabs

### AFTER finishing work:

```bash
git add .
git commit -m "Describe your changes"
git push
```

---

## 🧩 5. Branching Rules

### For new tasks/features:

```bash
git checkout -b feature/<your-task>
```

### When done:

Push branch:

```bash
git push -u origin feature/<your-task>
```

Create a **Pull Request** on GitHub and ask a teammate to review.

---

## 🧩 6. Rules for Unity Assets

### Automatically tracked by Git LFS:

* `.unity` (scenes)
* `.prefab`
* `.fbx`, `.obj`, `.png`, `.jpg`, `.psd`, `.tga`
* audio/video files
* material, animation files

### DO NOT add:

* `Library/`
* `Temp/`
* `Logs/`
* `Build/`
* `Builds/`
* `obj/`
* `*.csproj`, `*.user`, `*.sln`
* All automatically ignored by `.gitignore`

---

## 🧩 7. Fixing Common Problems

### 🔧 **Scenes not loading / assets missing**

Cause → You cloned without LFS.
Fix →

1. Delete folder
2. Run `git lfs install`
3. Clone again

### 🔧 **Merge conflicts inside .unity files**

Unity scenes are hard to merge.
Fix →

* Communicate before working on scenes
* Split work into separate scenes/prefabs
* Make feature branches small

### 🔧 **Large files not tracked**

Run:

```bash
git lfs track "*.psd"
git lfs track "*.fbx"
git add .gitattributes
git commit -m "Track missing LFS files"
```

---

## 🧩 8. Commit Message Format (Recommended)

```
[Feature] Added enemy AI

[Fix] Resolved camera clipping bug

[Refactor] Cleaned player movement script

[Art] Imported environment assets
```

---

## 🧩 9. Team Roles (Optional)

| Role           | Responsibility                      |
| -------------- | ----------------------------------- |
| Lead Developer | Approves PRs, resolves conflicts    |
| Asset Manager  | Ensures LFS files tracked correctly |
| Build Manager  | Creates test builds                 |
| QA Tester      | Tests changes before merging        |

---

## 🧩 10. Backup Strategy

* GitHub is primary version control
* Drive/OneDrive can store **project ZIPs** every 1–2 weeks
* Never work outside repo folder

---