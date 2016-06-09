- https://help.github.com/articles/configuring-a-remote-for-a-fork/ 
  - Once-off operation for the local repository to add the remote parent of the fork:

    ```sh
    git remote -v
    # origin	git@github.com:sul-dlss/dpn-server.git (fetch)
    # origin	git@github.com:sul-dlss/dpn-server.git (push)
    git remote add upstream https://github.com/dpn-admin/dpn-server.git
    git remote -v
    # origin	git@github.com:sul-dlss/dpn-server.git (fetch)
    # origin	git@github.com:sul-dlss/dpn-server.git (push)
    # upstream	https://github.com/dpn-admin/dpn-server.git (fetch)
    # upstream	https://github.com/dpn-admin/dpn-server.git (push)
    ```

- https://help.github.com/articles/syncing-a-fork/ 
  - Routine sync operation:

    ```sh
    git fetch -p upstream
    git checkout master
    git merge upstream/master
    git push
    ```

- TODO: identify release branch or tags to rebase our work