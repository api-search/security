---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Pluto Biosciences as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pluto Biosciences Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pluto Biosciences declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pluto Biosciences
provider_slug: pluto-biosciences
scheme_count: 2
schemes:
- evidence: Users complete OAuth 2.1 sign-in before the connector returns any data.
  name: Pluto OAuth
  type: oauth2
- evidence: This API token can be used to fetch data programmatically using a curl request or Pluto's R package.
  how_to_obtain: Generate a new API token on your Account page by clicking the "+ API token" button.
  name: Pluto API token
  type: apiKey
slug: pluto-biosciences-authentication
source_filename: pluto-biosciences-authentication.yml
source_heading: Authentication Profile
source_url: https://help.pluto.bio/articles/5873750249-enterprise-managed-authentication-for-pluto-bio
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.pluto.bio/articles/5873750249-enterprise-managed-authentication-for-pluto-bio\nsources:\n- https://help.pluto.bio/articles/5873750249-enterprise-managed-authentication-for-pluto-bio\n- https://help.pluto.bio/articles/6700389148-creating-your-api-token\ndescription: Authentication methods for Pluto Biosciences as documented.\nschemes:\n- type: oauth2\n  name: Pluto OAuth\n  evidence: Users complete OAuth 2.1 sign-in before the connector returns any data.\n- type: apiKey\n  name: Pluto API token\n  evidence: This API token can be used to fetch data programmatically using a curl request or Pluto's R package.\n  how_to_obtain: Generate a new API token on your Account page by clicking the \"+ API token\" button.\ndocs: https://help.pluto.bio/articles/5873750249-enterprise-managed-authentication-for-pluto-bio\n"
source_yaml_url: https://artifacts.apis.io/pluto-biosciences/authentication/pluto-biosciences-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Translational Science
- Biotechnology
- Platform
---
