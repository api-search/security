---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verily-openapi-generated.yml
  format: yaml
  label: Verily API
  slug: verily-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verily/openapi/_ae-authored/verily-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Verily Authentication
name_suffix: Authentication
oauth_flows: []
overview: Verily declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Verily
provider_slug: verily
scheme_count: 3
schemes:
- description: wb auth login launches an OAuth flow that opens a new tab in your web browser window where you'll complete the login process (Google account). A MANUAL browser mode exists for machines without a browser.
  name: BROWSER
  type: oauth2
- description: Google application default credentials; used by service accounts that Workbench support has invited and that have been registered, for automation.
  name: APP_DEFAULT_CREDENTIALS
  type: oauth2
- description: AWS IAM login mode of wb auth login.
  name: AWS_IAM
  type: aws-iam
slug: verily-authentication
source_filename: verily-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://support.workbench.verily.com/docs/references/cli_reference/wb/auth/login/\n- https://support.workbench.verily.com/docs/guides/cli/cli_install_and_run/\n- https://support.workbench.verily.com/docs/guides/admin/register_service_account/\n- https://support.workbench.verily.com/docs/guides/integrations/terraform/terraform_getting_started/\ndocs: https://support.workbench.verily.com/docs/references/cli_reference/wb/auth\nschemes:\n- type: oauth2\n  name: BROWSER\n  description: \"wb auth login launches an OAuth flow that opens a new tab in your web browser window where you'll complete the login process (Google account). A MANUAL browser mode exists for machines without a browser.\"\n- type: oauth2\n  name: APP_DEFAULT_CREDENTIALS\n  description: Google application default credentials; used by service accounts that Workbench support has invited and that have been registered, for automation.\n- type: aws-iam\n  name: AWS_IAM\n\
  \  description: AWS IAM login mode of wb auth login.\nnotes:\n- wb auth print-access-token prints the current access token; the Terraform provider reuses credentials from the Workbench CLI.\n- Non-Google identities are supported per https://support.workbench.verily.com/docs/guides/admin/use_nongoogle_identities/ (not read in detail).\n- No public OAuth scope reference is published, so no scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/verily/authentication/verily-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Healthcare
- Precision Health
- Life Sciences
- Health Data
- Artificial Intelligence
- Research
---
