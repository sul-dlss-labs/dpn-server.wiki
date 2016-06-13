# DLSS Best Practices

Notes on how this project meets recommended best-practices, documented at
  - https://github.com/sul-dlss/DeveloperPlaybook

### Version control
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/version_control.md
  - [x] git and github support
    - parent project is at https://github.com/dpn-admin/dpn-server
    - see also https://github.com/dpn-admin/DPN-REST-Wiki/blob/master/Git-Workflow.md

### Licensing
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/licensing.md
  - [x] parent project is covered by an open source license
    - see https://github.com/dpn-admin/dpn-server/blob/master/LICENSE.md
    - "Copyright (c) 2015, The Regents of the University of Michigan. All rights reserved."

### Rails projects
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/setting_up_rails_projects.md
  - [x] open source (as noted above)
  - [ ] use the config gem for configuration management
  - [x] implemented continuous integration
    - [x] travis: https://travis-ci.org/dpn-admin/dpn-server
    - [x] code coverage: https://codeclimate.com/github/dpn-admin/dpn-server
    - [ ] code style checking
      - [x] added rubocop to the DLSS fork
  - [x] default rails database
    - project parent is at https://github.com/dpn-admin/dpn-server/blob/master/config/database.yml.example
    - only a few additions to the rails defaults, mainly for the production environment
  - [x] use rspec-rails
    - see https://github.com/dpn-admin/dpn-server/tree/master/spec

### Documentation
- https://github.com/sul-dlss/DeveloperPlaybook/tree/master/best-practices/documentation
  - [ ] uses Yard
    - the parent project does not use Yard documentation

### README
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/howto_readme.md
  - [x] provides README.md
    - see https://github.com/dpn-admin/dpn-server/blob/master/README.md
    - contains most of the recommended content

### Deployment
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/deployment.md
  - [x] uses capistrano
    - our `Gemfile.local` includes DLSS deployment gems
    - there is an outstanding problem using bundle-audit with `Gemfile.local`
      - see https://github.com/sul-dlss/dlss-capistrano/issues/4
