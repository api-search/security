---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AminoAnalytica Authentication
name_suffix: Authentication
oauth_flows: []
overview: AminoAnalytica declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AminoAnalytica
provider_slug: aminoanalytica
scheme_count: 1
schemes:
- description: An API key set in the CLI with `amina auth set-key "ami_your_api_key"` ("required before running tools"); checked with `amina auth status`, removed with `amina auth logout`. The README example uses the placeholder ami_your_api_key.
  key_management_url: https://app.aminoanalytica.com/settings/api
  name: Amina API key
  transport: undocumented
  type: apiKey
slug: aminoanalytica-authentication
source_filename: aminoanalytica-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AminoAnalytica authentication\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://pypi.org/project/amina-cli/\ndocs: https://docs.aminoanalytica.com\nschemes:\n- type: apiKey\n  name: Amina API key\n  description: 'An API key set in the CLI with `amina auth set-key \"ami_your_api_key\"` (\"required before running tools\"); checked with `amina auth status`, removed with `amina auth logout`. The README example uses the placeholder ami_your_api_key.'\n  key_management_url: https://app.aminoanalytica.com/settings/api\n  transport: undocumented\nnote: No OpenAPI or HTTP reference is published, so the header or parameter that carries the key on the wire is not documented. Read from the amina-cli 0.6.0 README on PyPI; docs.aminoanalytica.com returned Cloudflare 525 on 2026-12-09. Auth endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/aminoanalytica/authentication/aminoanalytica-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Biodefense
- Diagnostics
- Biotechnology
- Artificial Intelligence
- Pandemic Preparedness
---
