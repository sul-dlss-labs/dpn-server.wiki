# Setup for dpn-dev.stanford.edu

## Deployment
```sh
git clone git@github.com:sul-dlss/dpn-server.git
git checkout sdr
bundle install
bundle exec cap development deploy
# accept the 'sdr' branch
```

Notes on `bundle-audit`:
  - If a deployment fails, it can be run manually to check and resolve the problem:

      ```sh
      gem install bundler-audit
      bundle-audit check --update
      ```
      - use `bundle update {gem}` to resolve vulnerabilities
      - re-run bundle-audit and commit/push the gem updates
      - redeploy the application
      - create a PR on the upstream project to fix these vulnerabilities
        - create a new branch and cherry-pick the commit with the gem updates
        - push the branch up and use github to create a PR on the upstream project
        - when the PR is merged, sync it and rebase in this fork of the project

## SSH for Admin Access

    $ kinit # get Kerberos tickets
    $ ssh dpn@dpn-dev # when Kerberos credentials allow it
    [dpn@dpn-dev ~]$ cd dpn-server/current/

## Configuration

The `dpn-dev` system is deployed using the rails `development` environment, see
- https://github.com/sul-dlss/dpn-server/blob/sdr/config/environments/development.rb

Some shared configuration files are kept in our private repositories at
- [private] https://github.com/sul-dlss/shared_configs/tree/dpn-dev-server
- [private] https://github.com/sul-dlss/puppet/blob/production/hieradata/node/dpn-dev.stanford.edu.eyaml

#### Initial Setup

```sh
# after ssh for admin access
cd ~/dpn-server/current/
bundle exec rake db:drop
bundle exec rake db:setup
bundle exec rake db:admin_user # reports credentials to console
# Run the test clusters, see https://github.com/dpn-admin/dpn-server/blob/master/Cluster.md
./script/setup_cluser.rb
./script/run_cluster.rb
```

- After this setup, check a basic API response on dpn-dev:
    
    ```sh
    $ curl -k -H "Authorization: Token token=sdr_token" -L https://dpn-dev.stanford.edu/api-v1/bag/
    {"count":0,"next":null,"previous":null,"results":[]}
    ```

- Note: if the `dpn-repl` project is also installed and has been setup and run before, then it may be necessary to first remove all the database modifications that it introduced.  This should be done first and then follow the setup above.  The way to remove `dpn-repl` database modifications:

    ```sh
    # after ssh for admin access
    cd ~/dpn-repl/current/
    bundle exec rake db:drop
    ```

#### Configuration Updates

```sh
# 1. modify, commit and push changes to
#    https://github.com/sul-dlss/shared_configs/tree/dpn-dev-server
# 2. ssh onto the server as the application user
cd ~/dpn-server/shared/repo_configs
git fetch --all
git reset --hard origin/dpn-dev-server
cp -rlf * ../
```

## Node Configuration for DPN-DEV

The dpn-dev nodes are described in a shared google-doc (request access to read and edit that document from the DPN project administrators).  Using the google-doc information, open a rails console session and modify the `Node` models to match; the node information can also be modified using the [admin-GUI](https://dpn-dev.stanford.edu/admin/node).

#### API Tokens
- https://github.com/dpn-admin/dpn-server#authentication
  - Using the google-doc information, open a rails console session and modify the node details to match; the node information can also be modified using the [admin-GUI](https://dpn-dev.stanford.edu/admin/node).
  - `private_auth_token`:  To create the API token for other nodes to access the SDR-DEV node, use the `rails console` to mint new tokens using `SecureRandom.uuid` and assign the value into `Node.private_auth_token`.  Then add the new UUID tokens into the google doc.  These tokens are the values we issue to the other nodes, so these values go into the table row for "SDR" as our "issuer" values.  For example:

      ```ruby
      # after ssh for admin access
      # run `bundle exec rails c` (dpn-dev runs in 'development' env, the default)
      node_name = 'chron'
      node = Node.find_by_name(node_name)
      node.private_auth_token = SecureRandom.uuid
      ```

  - Another way to mint an API token, using `ActiveSupport::MessageEncryptor`

      ```ruby
      timestamp = Time.now.to_i.to_s # seconds since epoch
      salt  = SecureRandom.base64(64)
      key   = ActiveSupport::KeyGenerator.new(timestamp).generate_key(salt)
      crypt = ActiveSupport::MessageEncryptor.new(key)
      node_name = 'chron'
      node = Node.find_by_name(node_name)
      node.private_auth_token = crypt.encrypt_and_sign(node.to_json)
      ```

  - From the google doc, copy and paste the "recipient" values from the "SDR" column.  These tokens are what we need to access the other nodes.  These values go into the `Node.auth_credential` field, e.g.

      ```ruby
      # after ssh for admin access
      # run `bundle exec rails c` (dpn-dev runs in 'development' env, the default)
      node_name = 'chron'
      node = Node.find_by_name(node_name)
      node.auth_credential = "paste_value_from_google_doc_here"
      ```

#### SSH/RSYNC keys
- https://github.com/dpn-admin/dpn-server#rsync
  - the DLSS dev-ops team should coordinate management of rsync users and associated ssh keys
  - the `dpn-dev` system will pull content from remote nodes over rsync using an ssh protocol
  - the `sdr` user account should have an ssh private/public key-pair, with the public key published in the shared google-doc

The DPN user accounts and data directories are:
```sh
[root@dpn-dev dpn]# find /dpn_data/ -type d
/dpn_data/
/dpn_data/staging
/dpn_data/repository
/dpn_data/sdr
/dpn_data/sdr/.ssh
/dpn_data/{remote_node_user}
/dpn_data/{remote_node_user}/.ssh
/dpn_data/{remote_node_user}/staging
```

The `{remote_node_user}` will provide a public ssh key in the google doc and it is added to `/dpn_data/{remote_node_user}/.ssh/authorized_keys`.

Adding a very basic test file:
```sh
cd /dpn_data/staging
cat > test.txt
# paste in some "Lorem ipsum" and Cnt-D
tar cvf test.tar test.txt 
rm test.txt
# then "ksu" as each remote node and
cd
cp /dpn_data/staging/test.tar ./staging/
ln -s /dpn_data/staging/test.tar ./staging/test_linked.tar
```

Testing an rsync file transfer from a remote node:
```sh
# ssh sdr@dpn-dev.stanford.edu
rsync -av --partial -q -k --copy-unsafe-links -e 'ssh -v -i /dpn_data/sdr/.ssh/id_rsa' sdr@rest-dev.lib.utexas.edu:/home/sdr/staging/test.tar ./
```

Testing remote node file transfers from dpn-dev, e.g. Texas Digital Repository (tdr) could run:
```sh
ssh tdr@dpn-dev.stanford.edu
rsync -av tdr@dpn-dev.stanford.edu:/dpn_data/tdr/staging/test.tar ./
rsync -avL tdr@dpn-dev.stanford.edu:/dpn_data/tdr/staging/test_linked.tar ./
```

#### HTTPS firewall
- Modify the firewall rules so that all the remote nodes in the google-doc are allowed to access HTTPS.


## Replication

Decide what you want to use for replication code.  Options:

1. Use the `delayed_job` jobs in `dpn-server`
2. Ask aptrust/chron/texas what they use, go from there.
3. Roll your own.

Assuming (1): ensure that `delayed_job` is running.  Run  `bundle exec rake jobs:work` to start a job worker.  The system may require running a few workers simultaneously.

## Synchronization

The [`dpn-sync` project](https://github.com/sul-dlss/dpn-sync) will synchronize registry records across the DPN nodes.  For details, see https://github.com/sul-dlss/dpn-sync

- the `dpn-sync` project was derived from the workers in the [`dpn-repl` project](https://github.com/sul-dlss/dpn-repl/wiki).  We found database conflicts that crashed `dpn-server` when setting up `dpn-repl` on `dpn-dev`.  To extract the synchronization code and to adopt the Sidekiq jobs framework, we created `dpn-sync`.
