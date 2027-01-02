---
anonymous_access: false
api_key_in: []
api_specs:
- filename: red-sift-audit-logs-api-openapi.yml
  format: yaml
  label: Red Sift Audit Logs API
  slug: red-sift-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-audit-logs-api-openapi.yml
- filename: red-sift-bulk-api-openapi.yml
  format: yaml
  label: Red Sift Bulk API
  slug: red-sift-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-bulk-api-openapi.yml
- filename: red-sift-dmarc-aggregate-reporting-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Aggregate Reporting API
  slug: red-sift-dmarc-aggregate-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-aggregate-reporting-api-openapi.yml
- filename: red-sift-dmarc-analyst-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Analyst API
  slug: red-sift-dmarc-analyst-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-analyst-api-openapi.yml
- filename: red-sift-dmarc-guardian-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Guardian API
  slug: red-sift-dmarc-guardian-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-guardian-api-openapi.yml
- filename: red-sift-dns-history-api-openapi.yml
  format: yaml
  label: Red Sift DNS History API
  slug: red-sift-dns-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dns-history-api-openapi.yml
- filename: red-sift-domains-api-openapi.yml
  format: yaml
  label: Red Sift Domains API
  slug: red-sift-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-domains-api-openapi.yml
- filename: red-sift-dynamic-dkim-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic DKIM API
  slug: red-sift-dynamic-dkim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-dkim-api-openapi.yml
- filename: red-sift-dynamic-dmarc-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic DMARC API
  slug: red-sift-dynamic-dmarc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-dmarc-api-openapi.yml
- filename: red-sift-dynamic-mta-sts-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic MTA-STS API
  slug: red-sift-dynamic-mta-sts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-mta-sts-api-openapi.yml
- filename: red-sift-dynamic-services-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic Services API
  slug: red-sift-dynamic-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-services-api-openapi.yml
- filename: red-sift-dynamic-spf-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic SPF API
  slug: red-sift-dynamic-spf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-spf-api-openapi.yml
- filename: red-sift-email-sources-api-openapi.yml
  format: yaml
  label: Red Sift Email Sources API
  slug: red-sift-email-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-email-sources-api-openapi.yml
- filename: red-sift-investigate-api-openapi.yml
  format: yaml
  label: Red Sift Investigate API
  slug: red-sift-investigate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-investigate-api-openapi.yml
- filename: red-sift-tags-api-openapi.yml
  format: yaml
  label: Red Sift Tags API
  slug: red-sift-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tags-api-openapi.yml
- filename: red-sift-tls-reports-api-openapi.yml
  format: yaml
  label: Red Sift TLS Reports API
  slug: red-sift-tls-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tls-reports-api-openapi.yml
- filename: red-sift-tools-api-openapi.yml
  format: yaml
  label: Red Sift Tools API
  slug: red-sift-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tools-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Red Sift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Red Sift declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Red Sift
provider_slug: red-sift
scheme_count: 1
schemes:
- evidence: All Red Sift APIs use the same authentication mechanism. Every request must include an API key in the Authorization header using the Api-Key scheme.
  header: Authorization
  how_to_obtain: API keys are created from the Red Sift IAM console. Each product has its own key management tab.
  location: header
  name: Api-Key
  type: apiKey
slug: red-sift-authentication
source_filename: red-sift-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.redsift.com/authentication/
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.redsift.com/authentication/\nsources:\n- https://docs.redsift.com/authentication/\n- https://docs.redsift.com/ondmarc/guides/getting-started/\n- https://docs.redsift.com/brandtrust/guides/getting-started/\n- https://docs.redsift.com/certificates/guides/getting-started/\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: Api-Key\n  evidence: All Red Sift APIs use the same authentication mechanism. Every request must include an API key in the Authorization header using the\n    Api-Key scheme.\n  location: header\n  header: Authorization\n  how_to_obtain: API keys are created from the Red Sift IAM console. Each product has its own key management tab.\nnote: No OAuth2, HTTP Bearer, HTTP Basic, JWT, HMAC, mTLS, or other schemes are documented.\ndocs: https://docs.redsift.com/authentication/\n"
source_yaml_url: https://artifacts.apis.io/red-sift/authentication/red-sift-authentication.yml
summary_line: 1 scheme
tags:
- Security
- Cybersecurity
- Threat Detection
- Incident Response
- Automation
---
