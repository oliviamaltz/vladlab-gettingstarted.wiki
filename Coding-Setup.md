# Coding Setup

Check out: <https://goodresearch.dev/>

The lab also has some tutorials: <https://github.com/vayzenb/vlad-lab/tree/main/tutorials>

## Installing Python and its accoutrements

### 1. Windows only: install WSL

If you're using a Windows PC, download [Windows Subsystem for Linux (WSL)](https://apps.microsoft.com/detail/9pdxgncfsczv?hl=en-us&gl=US) from the Microsoft Store.

- Most code and analyses we use run best on Linux. WSL lets you run Linux on your machine.
- If you're using a Mac or Linux machine, skip to step 2.
- For a general tutorial on using the terminal, see [Andy's Brain Book: Unix Intro](https://andysbrainbook.readthedocs.io/en/latest/unix/Unix_Intro.html).

### 2. Install Anaconda

Download and install Anaconda: <https://www.anaconda.com/download/success>

- The lab GitHub has a good [tutorial on using Anaconda](https://github.com/vayzenb/vlad-lab/blob/main/tutorials/anaconda_tutorial.md).
- Here's a [cheat sheet of common commands](https://docs.conda.io/projects/conda/en/stable/user-guide/cheatsheet.html).
- Anaconda (or conda) is a Python package manager. As you work with Python you will accumulate more and more packages and libraries. You may want to keep some of these in separate **environments** so that they don't interfere with each other — for example, one environment with fMRI analysis packages and another for machine learning.

**Installing:** I recommend using the command-line installer for your machine.

> **Windows users:** open the WSL terminal and install the **Linux** version.

Download the install file (`Anaconda3-x.x.x-Linux-x86_64.sh`) and run:

```bash
sh Anaconda3-x.x.x-Linux-x86_64.sh
```

**Using conda:** open the terminal and create an environment:

```bash
conda create --name myenv python=3.x
```

Replace `myenv` with your desired environment name and `3.x` with the version of Python you need.

After creating the environment, activate it:

```bash
conda activate myenv
```

To install packages like numpy or pandas:

```bash
conda install numpy pandas
```

### 3. Install VSCode

Download and install VSCode: <https://code.visualstudio.com/>

- VSCode is a code editor that supports nearly every programming language. It is particularly useful with Jupyter notebooks or with GitHub Copilot.
- **Windows users** can open VSCode from the WSL terminal by typing:

  ```bash
  code .
  ```

- You may need to install various packages or extensions to get full functionality. Google is your friend :)

## GitHub

Ever lose a file because you forgot to save? Or realize you want to go back to an old version of a file that you just can't find? Or, more likely, have files labeled `_v1`, `_v2`, … `_v16`, with no memory of what each version contained?

GitHub is a code repository that tracks the history of your files. Whenever possible, all project files — and especially code — should be organized in their own git repository.

- GitHub's guide: [Set up Git](https://docs.github.com/en/get-started/getting-started-with-git/set-up-git)
- The lab GitHub also has a good [tutorial on setting up your GitHub account](https://github.com/vayzenb/vlad-lab/blob/main/tutorials/git_setup.md).
