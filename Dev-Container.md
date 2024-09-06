### Guide: Setting Up a Dev Container in VS Code for Gigamonkey-data

This guide walks you through setting up a Dev Container in Visual Studio Code to contribute to the Gigamonkey-data project. A Dev Container provides an isolated environment with all the dependencies you need, so you don't have to install them locally. It's especially useful if you're using a non-x86 computer or want to avoid installing project dependencies on your local machine.

---

### Prerequisites

- **VS Code**: Make sure you have Visual Studio Code installed. If you don’t, you can download it from [here](https://code.visualstudio.com/).
- **Docker**: You need to have Docker installed and running on your machine since Dev Containers rely on Docker. You can install Docker from [here](https://www.docker.com/).

---

### Step-by-Step Guide

#### 1. Install the Dev Containers Extension

To use Dev Containers in VS Code, you'll need the **Dev Containers** extension.

- Open VS Code.
- Click on the **Extensions** icon in the sidebar (or press `Ctrl+Shift+X`).
- In the search bar, type "Dev Containers."
- Install the **Dev Containers** extension by Microsoft.

#### 2. Clone the Gigamonkey-data Repository

If you haven't cloned the repository yet:

1. Open a terminal (you can use VS Code's integrated terminal).
2. Run the following command:
   ```bash
   git clone https://github.com/DanielKrawisz/data.git
   ```

Replace `your-org` with the actual GitHub organization or user hosting the project.

#### 3. Open the Repository in VS Code

- Open VS Code, then go to **File > Open Folder** and navigate to the cloned `gigamonkey-data` repository.

#### 4. Initialize the Dev Container

The Gigamonkey-data repository already includes a `.devcontainer` folder. When you open the project in VS Code, it should automatically prompt you to open the project in a Dev Container.

- When prompted with **"Reopen in Container"**, click **Yes**.
  
If not prompted, follow these steps:

1. Press `Ctrl+Shift+P` to open the command palette.
2. Type **Dev Containers: Reopen in Container** and select it.

This will build the development environment defined in the `.devcontainer` configuration file. Depending on your internet speed, this could take a few minutes as it pulls the necessary Docker images and sets up the environment.

#### 5. Working Inside the Dev Container

Once the Dev Container is built, VS Code will connect to the container, and you'll be inside an isolated environment with all dependencies for Gigamonkey-data pre-installed.

From here, you can:

- Run commands as if you were working on a local machine.
- Access the project files and run/test the code directly from the Dev Container.

#### 6. Git Configuration and Push Warnings

By default, Git configurations inside the Dev Container are separate from your local machine. You may face issues when trying to commit or push changes to Git directly from the container. Some common issues include:

- **SSH keys not available**: Since the container is isolated, your SSH keys might not be accessible.
- **Git config issues**: Your global Git configurations (like user.name and user.email) may not be set.

##### How to Fix Push Issues from the Dev Container

1. **Configure Git Inside the Container**:

   First, ensure your Git credentials are set inside the container:

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

2. **Copy SSH Keys (Optional but Recommended)**:

   If you use SSH to authenticate with Git, you’ll need to copy your SSH keys into the Dev Container:

   - On your local machine, run:
     ```bash
     cat ~/.ssh/id_rsa.pub
     ```
   - Inside the Dev Container, add your key to the SSH agent:
     ```bash
     eval "$(ssh-agent -s)"
     mkdir -p ~/.ssh
     echo "YOUR_SSH_KEY_HERE" >> ~/.ssh/id_rsa.pub
     chmod 600 ~/.ssh/id_rsa
     ssh-add ~/.ssh/id_rsa
     ```

3. **Use Git Over HTTPS** (Alternative to SSH):

   If SSH setup seems tricky, you can switch to HTTPS for Git operations inside the Dev Container:

   - Change the Git remote URL:
     ```bash
     git remote set-url origin https://github.com/your-org/gigamonkey-data.git
     ```
   - Use your GitHub username and a Personal Access Token when prompted for credentials.

4. **Push From Your Local Machine**:

   If you encounter persistent push issues inside the container, you can make changes in the Dev Container, but push from your local environment:

   - Use the Dev Container for coding and testing.
   - Once done, commit your changes.
   - Exit the container and push changes from your local terminal.

   ```bash
   git add .
   git commit -m "Your message"
   git push origin main
   ```

---

### Conclusion

You now have a fully functioning Dev Container environment for working on Gigamonkey-data in VS Code. This setup will help you avoid dependency issues and streamline your workflow, especially if you are using a non-x86 system or want to keep your local environment clean.

While working inside the container is convenient, be cautious of Git push issues and apply the fixes mentioned above as needed.

If you encounter further issues or have questions, feel free to reach out to the community or project maintainers.