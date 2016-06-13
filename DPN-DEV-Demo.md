# DPN-DEV Demo

## Deployment

    git clone git@github.com:sul-dlss/dpn-server.git
    git checkout sul_summer_2016
    bundle install
    # Until we can fix the bundle-audit problem with the 'Gemfile.local' file, skip it.
    # See https://github.com/sul-dlss/dlss-capistrano/issues/4
    SKIP_BUNDLE_AUDIT=true bundle exec cap development deploy
    # accept the 'sul_summer_2016' branch

## Configuration

    kinit # get Kerberos tickets
    ssh dpn@dpn-dev # when Kerberos credentials allow it
    cd dpn-server/current
    bundle exec rake db:setup # might require 'db:dump' first
    bundle exec rake db:admin_user # reports credentials to console
    # Run the test clusters
    bundle exec ./script/setup_cluser.rb
    bundle exec ./script/run_cluster.rb


## Node Configuration for Test DPN

The DPN test nodes are described in a [google doc](https://docs.google.com/document/d/1klXDZkGLGrYfgfHPL3EqtVTgHtocjjSWIvKmR-uMw-A/edit#) (request access to read and update that document).  

#### SSH/RSYNC keys
The dev-ops team should coordinate management of rsync users and associated ssh keys, see:
  - https://github.com/dpn-admin/dpn-server#rsync

#### API Tokens

Using the google doc information, open a rails console session and modify the node details to match; the node information can also be modified using the [admin-GUI](https://dpn-dev.stanford.edu/admin/node).

To create the API token for other nodes to access the local SDR node, use the `rails console` to mint new tokens using `SecureRandom.uuid`.  Copy and paste the new UUID tokens into the [google doc](https://docs.google.com/document/d/1klXDZkGLGrYfgfHPL3EqtVTgHtocjjSWIvKmR-uMw-A/edit#).  These tokens are the values we issue to the other nodes, so these values go into the table row for "sdr" as our "issuer" values.  For example:

```
$ kinit
$ ssh dpn@dpn-dev
[dpn@dpn-dev ~]$ cd dpn-server/current/
[dpn@dpn-dev current]$ bundle exec rails c
Loading development environment (Rails 4.2.5.1)
2.2.0 :001 > chron = Node.find_by_name('chron')
2.2.0 :002 > chron.private_auth_token = SecureRandom.uuid
```

From the [google doc](https://docs.google.com/document/d/1klXDZkGLGrYfgfHPL3EqtVTgHtocjjSWIvKmR-uMw-A/edit#), copy and paste the "recipient" values from the "SDR" column.  These tokens are what we need to access the other nodes.  TO BE CONFIRMED:  these values go into the `chron.auth_credential` field, e.g.
```
$ kinit
$ ssh dpn@dpn-dev
[dpn@dpn-dev ~]$ cd dpn-server/current/
[dpn@dpn-dev current]$ bundle exec rails c
Loading development environment (Rails 4.2.5.1)
2.2.0 :001 > chron = Node.find_by_name('chron')
2.2.0 :002 > chron.auth_credential = "paste_value_from_google_doc_here"
```

## Check an API Response

To check a basic API response on dpn-dev:
```
$ curl -k -H "Authorization: Token token=sdr_token" -L https://dpn-dev.stanford.edu/api-v1/bag/
{"count":0,"next":null,"previous":null,"results":[]}
```
