---
api_specs:
- filename: spekit-searches-api-openapi.yml
  format: yaml
  label: Spekit Searches API
  slug: spekit-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spekit/openapi/spekit-searches-api-openapi.yml
- filename: spekit-spek-reactions-api-openapi.yml
  format: yaml
  label: Spekit Spek Reactions API
  slug: spekit-spek-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spekit/openapi/spekit-spek-reactions-api-openapi.yml
- filename: spekit-spek-views-api-openapi.yml
  format: yaml
  label: Spekit Spek Views API
  slug: spekit-spek-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spekit/openapi/spekit-spek-views-api-openapi.yml
- filename: spekit-user-activities-api-openapi.yml
  format: yaml
  label: Spekit User Activities API
  slug: spekit-user-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spekit/openapi/spekit-user-activities-api-openapi.yml
- filename: spekit-users-api-openapi.yml
  format: yaml
  label: Spekit Users API
  slug: spekit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spekit/openapi/spekit-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@spekit.co"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:infra+security@spekit.co"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spekit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
- bimi: false
  caa:
  - 0 iodef "mailto:security@spekit.co"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:infra+security@spekit.co"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spekit.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb 24 01:02:04 2027 GMT
  host: spekit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 01:00:56 2027 GMT
  host: api.spekit.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Spekit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spekit, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Spekit
provider_slug: spekit
slug: spekit-domain-security
source_filename: spekit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spekit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 01:02:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spekit.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:00:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spekit.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:security@spekit.co\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:infra+security@spekit.co\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: spekit.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@spekit.co\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:infra+security@spekit.co\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spekit/security/spekit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Software-as-a-Service
- Sales Enablement
- Revenue Enablement
- Digital Adoption
- Knowledge Management
- MCP
- Artificial Intelligence
- Analytics
- Sales
- Content Management
- Agents
- OAuth
- Authentication
---
