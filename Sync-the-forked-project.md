- https://help.github.com/articles/configuring-a-remote-for-a-fork/ 
  - Once-off operation for the local repository to add the remote parent of the fork:

    ```sh
    git remote -v
    # origin	git@github.com:sul-dlss/dpn-server.git (fetch)
    # origin	git@github.com:sul-dlss/dpn-server.git (push)
    git remote add dpn https://github.com/dpn-admin/dpn-server.git
    git remote -v
    # origin	git@github.com:sul-dlss/dpn-server.git (fetch)
    # origin	git@github.com:sul-dlss/dpn-server.git (push)
    # dpn	https://github.com/dpn-admin/dpn-server.git (fetch)
    # dpn	https://github.com/dpn-admin/dpn-server.git (push)
    ```

- https://help.github.com/articles/syncing-a-fork/ 
  - Routine sync operation:

    ```sh
    git fetch -p dpn
    git checkout master
    git merge dpn/master
    git push
    ```

- There are API version branches and release tags to rebase our deployment code
  - API version branches are listed at https://github.com/dpn-admin/dpn-server/branches, e.g.
    - `api-v1` > `sdr-api-v1`
    - `api-v2` > `sdr-api-v2`
  - Release tags are at https://github.com/dpn-admin/dpn-server/releases
