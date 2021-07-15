## Set-up remote 

1. Rename current Gitlab remote
  ```bash
  $ git remote rename origin gitlab
  ```

2. Update Git to add new remote to GitHub: 
  ```bash
  $ git remote add github git@github.com:arzukhanna/sudoku-python.git
  ```

3. Force push main branch from GitLab to GitHub
  ```bash
  $ git checkout main
  $ git push -fu github main
  ```
  
4. Push develop and feature branch from GitLab to GitHub
  ```bash
  $ git checkout develop
  $ git push -u github develop
  $ git checkout feature
  $ git push -u github feature
  ```

5. In GitHub, protect develop and main branches. These are long-lived and 
  should be "protected". ( Settings > Branches)

## Pipelines

A pipeline is declared using a YAML file, [.python.yml](https://github.com/arzukhanna/sudoku-python/tree/4-duplicate-project-on-github/.github/workflows) 
which is stored in directory, [.github/workflows/](https://github.com/arzukhanna/sudoku-python/tree/4-duplicate-project-on-github/.github/workflows).

### Workflow Commands 

| Syntax | Description |
| --------|-------------|
| name | Name of the workflow which appears in Actions tab of the GitHub repository. |
| on: [push] | Job runs every time a change is pushed. |
| jobs | Groups together all jobs to be run in workflow file. |
| runs-on: ubuntu-latest | Configures the job to run on an Ubuntu Linux runner (The job will execute on a fresh virtual machine hosted by GitHub.|
| steps |  Groups together all steps. Each nested item is a separate action / shell command.|
| cache | Manually caches workflow files. |
| `if: github.ref == 'refs/heads/main` | Will only run if on main branch. | 
