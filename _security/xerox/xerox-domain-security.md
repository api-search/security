---
api_specs:
- filename: xerox-eula-api-openapi.yml
  format: yaml
  label: Xerox EULA API
  slug: xerox-eula-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xerox/openapi/xerox-eula-api-openapi.yml
- filename: xerox-jobs-api-openapi.yml
  format: yaml
  label: Xerox Jobs API
  slug: xerox-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xerox/openapi/xerox-jobs-api-openapi.yml
- filename: xerox-provider-types-api-openapi.yml
  format: yaml
  label: Xerox Provider Types API
  slug: xerox-provider-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xerox/openapi/xerox-provider-types-api-openapi.yml
- filename: xerox-providers-api-openapi.yml
  format: yaml
  label: Xerox Providers API
  slug: xerox-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xerox/openapi/xerox-providers-api-openapi.yml
- filename: xerox-sites-api-openapi.yml
  format: yaml
  label: Xerox Sites API
  slug: xerox-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xerox/openapi/xerox-sites-api-openapi.yml
- filename: xerox-status-api-openapi.yml
  format: yaml
  label: Xerox Status API
  slug: xerox-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xerox/openapi/xerox-status-api-openapi.yml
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
  domain: xerox.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: www.xerox.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: publicprintapi.services.xerox.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Xerox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xerox, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Xerox
provider_slug: xerox
slug: xerox-domain-security
source_filename: xerox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xerox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: false\n- host: publicprintapi.services.xerox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: xerox.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xerox/security/xerox-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Document Management
- Enterprise
- Fortune 500
- Managed Print Services
- Print Services
- Printing
---
