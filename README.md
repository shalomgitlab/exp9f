mkdir exp9
cd exp9
git init

vi project.txt
# Press i and type:
# Initial project
# Press Esc, type :wq and press Enter

git add project.txt
git commit -m "Initial project commit"

git checkout -b feature

vi project.txt
# Press G, then o
# Type: Project updated 1
# Press Esc, type :wq and press Enter

git add project.txt
git commit -m "project commit 1"

vi project.txt
# Press G, then o
# Type: Project updated 2
# Press Esc, type :wq and press Enter

git add project.txt
git commit -m "project commit 2"

vi project.txt
# Press G, then o
# Type: Project updated 3
# Press Esc, type :wq and press Enter

git add project.txt
git commit -m "project commit 3"

vi project.txt
# Press G, then o
# Type: Project updated 4
# Press Esc, type :wq and press Enter

git add project.txt
git commit -m "project commit 4"

vi project.txt
# Press G, then o
# Type: Project updated 5
# Press Esc, type :wq and press Enter

git add project.txt
git commit -m "project commit 5"

git checkout master

git log feature --oneline

# Copy the commit ID you want from the output above
git cherry-pick COMMIT_ID

# If a conflict occurs, resolve it using vi, then:
git add project.txt
git cherry-pick --continue

# Verify cherry-picked commits
git log --oneline
