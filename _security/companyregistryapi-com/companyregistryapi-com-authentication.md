---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for CompanyRegistryAPI.com
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CompanyRegistryAPI.com (Coragrid) Authentication
name_suffix: Authentication
oauth_flows: []
overview: CompanyRegistryAPI.com (Coragrid) declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CompanyRegistryAPI.com (Coragrid)
provider_slug: companyregistryapi-com
scheme_count: 2
schemes:
- evidence: The CompanyRegistryAPI.com free API at `https://api.companyregistryapi.com` needs no key, account, cookie or `Authorization` header.
  name: No credentials
  type: other
- evidence: 'Send the key only to `https://api.coragrid.com`, as `Authorization: Bearer <API_KEY>`.'
  header: Authorization
  how_to_obtain: Request a key at https://coragrid.com/request-access, then store it with `cgd auth login` or inject it via the CORAGRID_API_KEY environment variable.
  location: header
  name: Coragrid API key
  type: http-bearer
slug: companyregistryapi-com-authentication
source_filename: companyregistryapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://companyregistryapi.com/auth.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://companyregistryapi.com/auth.md\nsources:\n- https://companyregistryapi.com/auth.md\n- https://companyregistryapi.com/api-key.md\n- https://companyregistryapi.com/api-key\n- https://companyregistryapi.com/agents.md\ndescription: Authentication methods for CompanyRegistryAPI.com\nschemes:\n- type: other\n  name: No credentials\n  evidence: The CompanyRegistryAPI.com free API at `https://api.companyregistryapi.com` needs no key, account, cookie or `Authorization` header.\n- type: http-bearer\n  name: Coragrid API key\n  evidence: 'Send the key only to `https://api.coragrid.com`, as `Authorization: Bearer <API_KEY>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Request a key at https://coragrid.com/request-access, then store it with `cgd auth login` or inject it via the CORAGRID_API_KEY\n    environment variable.\ndocs: https://companyregistryapi.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/companyregistryapi-com/authentication/companyregistryapi-com-authentication.yml
summary_line: 2 schemes
tags:
- Company Data
- Search
- Registry
- Free Tier
- International
- JSON
- Coragrid
---
