# Setup for dpn-dev.stanford.edu

## Deployment

    git clone git@github.com:sul-dlss/dpn-server.git
    git checkout sul_summer_2016
    bundle install
    SKIP_BUNDLE_AUDIT=true bundle exec cap development deploy
    # accept the 'sul_summer_2016' branch

Notes on `bundle-audit`:
  - There is a problem running bundle-audit with a 'Gemfile.local' file, documented in:
    - https://github.com/sul-dlss/dlss-capistrano/issues/4
    - https://github.com/cbeer/capistrano-bundle_audit/pull/5
  - Until it is fixed, run it locally:

      ```sh
      gem install bundler-audit
      bundle-audit check --update
      ```

## SSH for Admin Access

    $ kinit # get Kerberos tickets
    $ ssh dpn@dpn-dev # when Kerberos credentials allow it
    [dpn@dpn-dev ~]$ cd dpn-server/current/

## Configuration

Some shared configuration files are kept in our private repositories at
  - [private] https://github.com/sul-dlss/shared_configs/tree/dpn-dev
  - [private] https://github.com/sul-dlss/puppet/blob/production/hieradata/node/dpn-dev.stanford.edu.eyaml

Run some rake tasks to populate some database records:

    # after ssh for admin access
    [dpn@dpn-dev current]$ bundle exec rake db:setup # might require 'db:dump' first
    [dpn@dpn-dev current]$ bundle exec rake db:admin_user # reports credentials to console
    # Run the test clusters, see https://github.com/dpn-admin/dpn-server/blob/master/Cluster.md
    [dpn@dpn-dev current]$ bundle exec ./script/setup_cluser.rb
    [dpn@dpn-dev current]$ bundle exec ./script/run_cluster.rb

## Node Configuration for DPN-DEV

The dpn-dev nodes are described in a shared google-doc (request access to read and edit that document from the DPN project administrators).

#### SSH/RSYNC keys
- https://github.com/dpn-admin/dpn-server#rsync
  - the DLSS dev-ops team should coordinate management of rsync users and associated ssh keys
  - the `dpn-dev` system will pull content from remote nodes over rsync using an ssh protocol
  - the `dpn` user account should have an ssh private/public key-pair, with the public key published in the shared google-doc

#### HTTPS firewall
- Modify the firewall rules so that all the remote nodes in the google-doc are allowed to access HTTPS.

#### API Tokens
- https://github.com/dpn-admin/dpn-server#authentication
  - Using the google-doc information, open a rails console session and modify the node details to match; the node information can also be modified using the [admin-GUI](https://dpn-dev.stanford.edu/admin/node).
  - `private_auth_token`:  To create the API token for other nodes to access the SDR-DEV node, use the `rails console` to mint new tokens using `SecureRandom.uuid` and assign the value into `Node.private_auth_token`.  Then add the new UUID tokens into the google doc.  These tokens are the values we issue to the other nodes, so these values go into the table row for "SDR" as our "issuer" values.  For example:

      ```
      # after ssh for admin access
      [dpn@dpn-dev current]$ bundle exec rails c
      Loading development environment (Rails 4.2.5.1)
      2.2.0 :001 > chron = Node.find_by_name('chron')
      2.2.0 :002 > chron.private_auth_token = SecureRandom.uuid
      ```

  - From the google doc, copy and paste the "recipient" values from the "SDR" column.  These tokens are what we need to access the other nodes.  These values go into the `Node.auth_credential` field, e.g.

      ```
      # after ssh for admin access
      [dpn@dpn-dev current]$ bundle exec rails c
      Loading development environment (Rails 4.2.5.1)
      2.2.0 :001 > chron = Node.find_by_name('chron')
      2.2.0 :002 > chron.auth_credential = "paste_value_from_google_doc_here"
      ```

- To check a basic API response on dpn-dev:
    
    ```
    $ curl -k -H "Authorization: Token token=private_auth_token" -L https://dpn-dev.stanford.edu/api-v1/bag/
    {"count":0,"next":null,"previous":null,"results":[]}
    ```

## Replication

Decide what you want to use for replication code.  Options:

1. Use the `delayed_job` jobs in `dpn-server`
2. Ask aptrust/chron/texas what they use, go from there.
3. Roll your own.

Assuming (1): ensure that `delayed_job` is running.  Run  `bundle exec rake jobs:work` to start a job worker.  The system may require running a few workers simultaneously.

## Synchronization

The `dpn-repl` project will synchronize registry records across the DPN nodes.
- Deploy and configure `dpn-repl` to any machine.
  - For details, see https://github.com/sul-dlss/dpn-repl/wiki
- Use the same database as `dpn-server`.  This will allow `dpn-repl` to automatically pick up the node information from `dpn-server`.
- List this machine's URL/IP address in the google doc.  Other nodes must grant this box HTTPS access.  
- Configure `delayed_job` to run (as above).  These queues/workers are not shared, a single worker is sufficient.
- Install a `crontab` to run `dpn-repl` jobs.  `bundle exec whenever` will display a usable `crontab`.  If you’re using Capistrano, you’ll want to replace the 'datetime' stanza with 'current'.
