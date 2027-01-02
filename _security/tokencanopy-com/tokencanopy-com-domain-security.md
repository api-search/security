---
api_specs:
- filename: tokencanopy-com-artifacts-api-openapi.yml
  format: yaml
  label: Token Canopy Artifacts API
  slug: tokencanopy-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-artifacts-api-openapi.yml
- filename: tokencanopy-com-changes-api-openapi.yml
  format: yaml
  label: Token Canopy Changes API
  slug: tokencanopy-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-changes-api-openapi.yml
- filename: tokencanopy-com-discovery-api-openapi.yml
  format: yaml
  label: Token Canopy Discovery API
  slug: tokencanopy-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-discovery-api-openapi.yml
- filename: tokencanopy-com-downloads-api-openapi.yml
  format: yaml
  label: Token Canopy Downloads API
  slug: tokencanopy-com-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-downloads-api-openapi.yml
- filename: tokencanopy-com-drives-api-openapi.yml
  format: yaml
  label: Token Canopy Drives API
  slug: tokencanopy-com-drives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-drives-api-openapi.yml
- filename: tokencanopy-com-folders-api-openapi.yml
  format: yaml
  label: Token Canopy Folders API
  slug: tokencanopy-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-folders-api-openapi.yml
- filename: tokencanopy-com-grants-api-openapi.yml
  format: yaml
  label: Token Canopy Grants API
  slug: tokencanopy-com-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-grants-api-openapi.yml
- filename: tokencanopy-com-health-api-openapi.yml
  format: yaml
  label: Token Canopy Health API
  slug: tokencanopy-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-health-api-openapi.yml
- filename: tokencanopy-com-navigation-api-openapi.yml
  format: yaml
  label: Token Canopy Navigation API
  slug: tokencanopy-com-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-navigation-api-openapi.yml
- filename: tokencanopy-com-search-api-openapi.yml
  format: yaml
  label: Token Canopy Search API
  slug: tokencanopy-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-search-api-openapi.yml
- filename: tokencanopy-com-shares-api-openapi.yml
  format: yaml
  label: Token Canopy Shares API
  slug: tokencanopy-com-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-shares-api-openapi.yml
- filename: tokencanopy-com-shares-redemption-api-openapi.yml
  format: yaml
  label: Token Canopy Shares Redemption API
  slug: tokencanopy-com-shares-redemption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-shares-redemption-api-openapi.yml
- filename: tokencanopy-com-sheets-api-openapi.yml
  format: yaml
  label: Token Canopy Sheets API
  slug: tokencanopy-com-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-sheets-api-openapi.yml
- filename: tokencanopy-com-uploads-api-openapi.yml
  format: yaml
  label: Token Canopy Uploads API
  slug: tokencanopy-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-uploads-api-openapi.yml
- filename: tokencanopy-com-versions-api-openapi.yml
  format: yaml
  label: Token Canopy Versions API
  slug: tokencanopy-com-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-versions-api-openapi.yml
- filename: tokencanopy-com-viewer-sessions-api-openapi.yml
  format: yaml
  label: Token Canopy Viewer Sessions API
  slug: tokencanopy-com-viewer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-viewer-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tokencanopy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Feb 10 09:30:38 2027 GMT
  host: tokencanopy.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 12 10:31:01 2027 GMT
  host: drive.tokencanopy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Token Canopy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Token Canopy, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Token Canopy
provider_slug: tokencanopy-com
slug: tokencanopy-com-domain-security
source_filename: tokencanopy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tokencanopy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:30:38 2027 GMT\n  hsts: false\n- host: drive.tokencanopy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 10:31:01 2027 GMT\n  hsts: null\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tokencanopy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tokencanopy-com/security/tokencanopy-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Collaboration
- Workspace
- Privacy
- Email
---
