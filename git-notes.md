# create a demo folder and go inside
mkdir git-demo && cd git-demo

# initialize git
git init

# create a .gitignore (optional but good practice)
printf "__pycache__/\nnode_modules/\n.DS_Store\n" > .gitignore

# add a first file
printf "# Git Demo\n\nFirst commit.\n" > README.md

# stage and commit
git add .
git commit -m "chore: initial commit"


git status
git log --oneline --graph --decorate --all
