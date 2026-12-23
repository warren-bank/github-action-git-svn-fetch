# [git svn fetch](https://github.com/warren-bank/github-action-git-svn-fetch)

`git svn fetch` is a [GitHub Action](https://github.com/features/actions) that keeps a GitHub repository up to date as a mirror of an external SVN repository.
It will fetch all commits from the TRUNK branch in the specified SVN repository.

## Create from Template

If you'd prefer to use the GitHub UI instead of the CLI, you can use the [template repository](https://github.com/warren-bank/github-action-git-svn-fetch-template).

#### Instructions:

1. Click [this template](https://github.com/warren-bank/github-action-git-svn-fetch-template/generate)
2. Name your new GitHub repository
3. [Configure](#configuration) variables and secrets
4. Run the workflow manually, or wait until the first scheduled run

## Manual Setup

To create a mirror, start by creating a repository locally and creating a branch to hold the [workflow file](https://github.com/warren-bank/github-action-git-svn-fetch-template/raw/git-svn-fetch/.github/workflows/mirror.yml).

#### Instructions:

1. Add a new empty GitHub repository
2. [Configure](#configuration) variables and secrets
3. Run _bash_ script:
   ```bash
   gh_user_name='warren-bank'
   gh_repo_name='svn-mirror'
   gh_default_branch_name='git-svn-fetch'
   gh_action_filename='mirror.yml'
   
   mkdir -p "${gh_repo_name}/.github/workflows"
   wget -O "${gh_repo_name}/.github/workflows/${gh_action_filename}" "https://github.com/warren-bank/github-action-git-svn-fetch-template/raw/git-svn-fetch/.github/workflows/mirror.yml"
   
   # edit the workflow file
   if [ ! "$gh_default_branch_name" == "git-svn-fetch" ];then
     sed -i "s/- git-svn-fetch/- ${gh_default_branch_name}/g" "${gh_repo_name}/.github/workflows/${gh_action_filename}"
   fi
   
   echo 'optional: manually edit the workflow file to make additional configuration changes before commit'
   echo '  - name of the default GitHub branch that holds this workflow file (default: "git-svn-fetch")'
   echo '  - schedule for running the cron job (default: "0 0 * * *" → every day at 00:00 → 12:00 AM midnight)'
   echo ''
   read -n 1 -s -r -p 'Press any key to continue...'
   echo ''
   
   cd "$gh_repo_name"
   git init
   git remote add origin "git@github.com:${gh_user_name}/${gh_repo_name}.git"
   git checkout --orphan "$gh_default_branch_name"
   git add --all .
   git commit -m "$gh_default_branch_name"
   git push -f origin "$gh_default_branch_name"
   ```

## Configuration

1. Add: _Repository variables_
   * in your new GitHub repository:
     ```text
     Settings → Secrets and variables → Actions → Variables → New repository variable
     ```
   * variables:
     1. `GIT_SVN_VERSION`
        - description: version of `git-svn` to install
        - required: `true`
        - default: `1:2.53.0-1ubuntu1.2`
     2. `LOCAL_GIT_BRANCH`
        - description: name of target branch in local GIT repository
        - required: `true`
        - default: `main`
     3. `REMOTE_SVN_REPO_URL`
        - description: URL of remote SVN repository
        - required: `true`
     4. `USE_STDLAYOUT`
        - description: any non-empty value causes `git svn init` to include the `--stdlayout` option
        - required: `false`
     5. `HARD_RESET`
        - description: any non-empty value causes `LOCAL_GIT_BRANCH` to be deleted and recreated prior to fetch
        - required: `false`
2. Add: _Repository secrets_
   * in your new GitHub repository:
     ```text
     Settings → Secrets and variables → Actions → Secrets → New repository secret
     ```
   * secrets:
     1. `REMOTE_SVN_USERNAME`
        - description: username of remote SVN repository
        - required: `false`
     2. `REMOTE_SVN_PASSWORD`
        - description: password of remote SVN repository
        - required: `false`

## Usage

The workflow will start immediately, and mirror the remote SVN repository to `LOCAL_GIT_BRANCH`.
This occurs every time the default GitHub branch that holds this workflow file is pushed;
a force push will also trigger the workflow, which may be necessary after the initial configuration.

The workflow will continue to run on the schedule specified on the `cron` line.

You can also run the workflow manually by selecting it in the `Actions` tab on GitHub.

## Legal

* copyright: [Warren Bank](https://github.com/warren-bank)
* license: [GPL-2.0](https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt)
