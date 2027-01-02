---
anonymous_access: false
api_key_in: []
auth_types: []
description: Runners.io uses GitHub authentication via OAuth Apps, Personal Access Tokens, and GitHub App installation tokens.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Runners.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Runners.io declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Runners.io
provider_slug: runners-io
scheme_count: 3
schemes:
- evidence: The OAuth App wording means an app's token without the workflow scope, such as the GitHub CLI's; the Personal Access Token wording, a classic token without it.
  how_to_obtain: Obtain via the OAuth App (e.g., GitHub CLI) and refresh with `gh auth refresh --scopes workflow`.
  name: OAuth App token
  type: oauth2
- evidence: 'The Personal Access Token wording: a classic personal access token. Its full line is “refusing to allow a Personal Access Token to create or update workflow `.github/workflows/ci.yml` without `workflow` scope”.'
  how_to_obtain: Create a new PAT on GitHub with the `workflow` scope checked.
  name: Personal Access Token
  scopes:
  - workflow
  type: http-bearer
- evidence: Inside a job, the default token is a GitHub App installation token, which is why a push from a workflow gets the GitHub App wording.
  how_to_obtain: Installed via the Runners.io GitHub App; token is provided as `GITHUB_TOKEN` in workflows.
  name: GitHub App installation token
  scopes:
  - Workflows permission
  type: http-bearer
slug: runners-io-authentication
source_filename: runners-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.runners.io/blog/github-actions-refusing-to-allow-oauth-app-workflow-scope.md?utm_source=llms_txt&utm_medium=feed&utm_campaign=llms_txt
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.runners.io/blog/github-actions-refusing-to-allow-oauth-app-workflow-scope.md?utm_source=llms_txt&utm_medium=feed&utm_campaign=llms_txt\nsources:\n- https://www.runners.io/blog/github-actions-refusing-to-allow-oauth-app-workflow-scope.md?utm_source=llms_txt&utm_medium=feed&utm_campaign=llms_txt\n- https://www.runners.io/docs/getting-started/quickstart?utm_source=llms_txt&utm_medium=feed&utm_campaign=llms_txt\n- https://www.runners.io/docs/getting-started/introduction?utm_source=llms_txt&utm_medium=feed&utm_campaign=llms_txt\n- https://www.runners.io/docs/getting-started/connecting?utm_source=llms_txt&utm_medium=feed&utm_campaign=llms_txt\ndescription: Runners.io uses GitHub authentication via OAuth Apps, Personal Access Tokens, and GitHub App installation tokens.\nschemes:\n- type: oauth2\n  name: OAuth App token\n  evidence: The OAuth App wording means an app's token\
  \ without the workflow scope, such as the GitHub CLI's; the Personal Access Token wording,\n    a classic token without it.\n  how_to_obtain: Obtain via the OAuth App (e.g., GitHub CLI) and refresh with `gh auth refresh --scopes workflow`.\n- type: http-bearer\n  name: Personal Access Token\n  evidence: 'The Personal Access Token wording: a classic personal access token. Its full line is “refusing to allow a Personal Access Token to\n    create or update workflow `.github/workflows/ci.yml` without `workflow` scope”.'\n  scopes:\n  - workflow\n  how_to_obtain: Create a new PAT on GitHub with the `workflow` scope checked.\n- type: http-bearer\n  name: GitHub App installation token\n  evidence: Inside a job, the default token is a GitHub App installation token, which is why a push from a workflow gets the GitHub App wording.\n  scopes:\n  - Workflows permission\n  how_to_obtain: Installed via the Runners.io GitHub App; token is provided as `GITHUB_TOKEN` in workflows.\ndocs: https://www.runners.io/blog/github-actions-refusing-to-allow-oauth-app-workflow-scope.md?utm_source=llms_txt&utm_medium=feed&utm_campaign=llms_txt\n"
source_yaml_url: https://artifacts.apis.io/runners-io/authentication/runners-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- CI/CD
- Cloud
- Automation
- DevOps
---
