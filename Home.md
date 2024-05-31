Welcome to the C-Programming-Tutorial-codeswithpankaj wiki!

Step-by-step tutorial to get you started with Git:

### Step 1: Install Git
- **Windows**: Download and install Git from [git-scm.com](https://git-scm.com/).
- **Mac**: Install Git using Homebrew: `brew install git`.
- **Linux**: Use your package manager, for example: `sudo apt-get install git`.

### Step 2: Configure Git
Open your terminal and set your username and email:
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Step 3: Create a Local Repository
1. Create a new directory for your project:
    ```bash
    mkdir my_project
    cd my_project
    ```
2. Initialize a Git repository:
    ```bash
    git init
    ```

### Step 4: Add Files and Make Your First Commit
1. Create a new file:
    ```bash
    echo "Hello, Git!" > hello.txt
    ```
2. Check the status of your repository:
    ```bash
    git status
    ```
3. Add the file to the staging area:
    ```bash
    git add hello.txt
    ```
4. Commit the file:
    ```bash
    git commit -m "Add hello.txt with a greeting message"
    ```

### Step 5: Connect to a Remote Repository (GitHub)
1. Go to [GitHub](https://github.com/) and create a new repository (don't initialize it with a README).
2. Connect your local repository to GitHub:
    ```bash
    git remote add origin https://github.com/yourusername/your-repo-name.git
    ```

### Step 6: Push Changes to GitHub
1. Push your commits to the remote repository:
    ```bash
    git push -u origin master
    ```

### Step 7: Making Changes and Updating the Repository
1. Make changes to your file:
    ```bash
    echo "Adding more content" >> hello.txt
    ```
2. Check the status and see the changes:
    ```bash
    git status
    ```
3. Add and commit the changes:
    ```bash
    git add hello.txt
    git commit -m "Update hello.txt with additional content"
    ```
4. Push the changes to GitHub:
    ```bash
    git push
    ```

### Step 8: Working with Branches
1. Create a new branch:
    ```bash
    git branch new-feature
    ```
2. Switch to the new branch:
    ```bash
    git checkout new-feature
    ```
3. Make changes and commit them in the new branch:
    ```bash
    echo "This is a new feature" > feature.txt
    git add feature.txt
    git commit -m "Add new feature"
    ```
4. Push the new branch to GitHub:
    ```bash
    git push -u origin new-feature
    ```

### Step 9: Merging Branches
1. Switch back to the master branch:
    ```bash
    git checkout master
    ```
2. Merge the new branch into the master branch:
    ```bash
    git merge new-feature
    ```
3. Push the changes to GitHub:
    ```bash
    git push
    ```

### Step 10: Cloning a Repository
1. Clone a repository from GitHub:
    ```bash
    git clone https://github.com/username/repo-name.git
    ```

This is a basic overview to get you started with Git. As you become more comfortable, you'll learn more advanced features and workflows.
