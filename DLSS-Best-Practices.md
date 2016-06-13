# DLSS Best Practices

Notes on how this project meets recommended best-practices, documented at
  - https://github.com/sul-dlss/DeveloperPlaybook

## Rails projects
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/setting_up_rails_projects.md
  - [x] open source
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
