---
anonymous_access: false
api_key_in: []
api_specs:
- filename: liquibase-openapi-generated.yml
  format: yaml
  label: Liquibase API
  slug: liquibase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquibase/openapi/_ae-authored/liquibase-openapi-generated.yml
auth_types: []
description: Authenticate with Snowflake OAuth
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Liquibase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Liquibase declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Liquibase
provider_slug: liquibase
scheme_count: 1
schemes:
- evidence: In the liquibase.properties file, add your token under the authMechanism=OAUTH section.
  how_to_obtain: Generate your own token by following the Snowflake authenticator documentation.
  location: property
  name: OAuth token
  type: other
slug: liquibase-authentication
source_filename: liquibase-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.liquibase.com/secure/integration-guide-5-2-2/authenticate-with-snowflake-oauth
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.liquibase.com/secure/integration-guide-5-2-2/authenticate-with-snowflake-oauth\nsources:\n- https://docs.liquibase.com/secure/integration-guide-5-2-2/authenticate-with-snowflake-oauth\ndescription: Authenticate with Snowflake OAuth\nschemes:\n- type: other\n  name: OAuth token\n  evidence: In the liquibase.properties file, add your token under the authMechanism=OAUTH section.\n  location: property\n  how_to_obtain: Generate your own token by following the Snowflake authenticator documentation.\ndocs: https://docs.liquibase.com/secure/integration-guide-5-2-2/authenticate-with-snowflake-oauth\n"
source_yaml_url: https://artifacts.apis.io/liquibase/authentication/liquibase-authentication.yml
summary_line: 1 scheme
tags:
- Database
- DevOps
- Change Management
- Automation
- Governance
---
