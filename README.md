## IMPORTANT USER INFORMATION:

(Instructions assume Visual Studio Code)

1. Run Commands below in Anaconda Prompt

    conda create -n env_ISLP python=3.11 -y

    conda activate env_ISLP

    pip install ISLP ipykernel jupyter seaborn scipy scikit-learn statsmodels matplotlib

    python -m ipykernel install --user --name env_ISLP --display-name "Python (env_ISLP)"

2. If you already opened the file in vscode: Reload the window (Press Ctrl+Shift+P then type Reload and select Developer: Reload Window)

3. When prompted: Select Kernel > Python Environments > env_ISLP

4. Addition for NN Keras/Tensorflow 

    pip install keras
    pip install tensorflow

   (Instructions for Github)

VS Code: open the folder (File → Open Folder), then open the built-in terminal (Ctrl+`). It starts in that folder automatically.

1. Initial Setup

    git init
    git branch -M main

    git config user.name "Ashley Sams"
    git config user.email "ashleysams90@gmail.com"
    git branch -M main
    git status

    (Create .gitignore)
    Add-Content .gitignore "superconductivty+data.ZIP.zip"
    Add-Content .gitignore "Paper_Superconductor.pdf"
    Add-Content .gitignore ".ipynb_checkpoints/"
    Add-Content .gitignore "__pycache__/"
    type .gitignore
    git status

    git add .
    git commit -m "Initial commit: Notebook and Dataset"

    git remote add origin https://github.com/ashleysams90/MAST6100---Machine-Learning-and-Deep-Learning---Final-Project.git
    git push -u origin main


2. Commit 

    git add .
    git commit -m "Improved plots for EDA"
    git push

3. Notes

    This stuff is all due to using the Uni PCs (they can be a pain)

    git config --global --add safe.directory '%(prefix)///files.kent.ac.uk/usersa/aps61/Home/My Files/YEAR 3/MAST6100 Machine Learning and Deep Learning/FINAL PROJECT'

    git rev-parse --show-toplevel

    git log --oneline
