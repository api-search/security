---
api_specs:
- filename: zero-trust-network-access-deployment-groups-api-openapi.yml
  format: yaml
  label: Zero Trust Network Access Deployment Groups API
  slug: zero-trust-network-access-deployment-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zero-trust-network-access/openapi/zero-trust-network-access-deployment-groups-api-openapi.yml
- filename: zero-trust-network-access-devices-api-openapi.yml
  format: yaml
  label: Zero Trust Network Access Devices API
  slug: zero-trust-network-access-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zero-trust-network-access/openapi/zero-trust-network-access-devices-api-openapi.yml
- filename: zero-trust-network-access-dex-tests-api-openapi.yml
  format: yaml
  label: Zero Trust Network Access DEX Tests API
  slug: zero-trust-network-access-dex-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zero-trust-network-access/openapi/zero-trust-network-access-dex-tests-api-openapi.yml
- filename: zero-trust-network-access-ip-profiles-api-openapi.yml
  format: yaml
  label: Zero Trust Network Access IP Profiles API
  slug: zero-trust-network-access-ip-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zero-trust-network-access/openapi/zero-trust-network-access-ip-profiles-api-openapi.yml
- filename: zero-trust-network-access-registrations-api-openapi.yml
  format: yaml
  label: Zero Trust Network Access Registrations API
  slug: zero-trust-network-access-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zero-trust-network-access/openapi/zero-trust-network-access-registrations-api-openapi.yml
- filename: zero-trust-network-access-warp-override-api-openapi.yml
  format: yaml
  label: Zero Trust Network Access WARP Override API
  slug: zero-trust-network-access-warp-override-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zero-trust-network-access/openapi/zero-trust-network-access-warp-override-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cloudflare.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - stripe
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zscaler.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - zoom
hosts:
- cert_expires: Feb 13 10:17:38 2027 GMT
  host: www.cloudflare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 12 23:59:59 2027 GMT
  host: www.zscaler.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 17:46:28 2027 GMT
  host: www.netskope.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zero Trust Network Access Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zero Trust Network Access, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Zero Trust Network Access
provider_slug: zero-trust-network-access
slug: zero-trust-network-access-domain-security
source_filename: zero-trust-network-access-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudflare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:17:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.zscaler.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.netskope.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 17:46:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cloudflare.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zscaler.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zero-trust-network-access/security/zero-trust-network-access-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Access Control
- Cloud Security
- Cybersecurity
- Identity and Access Management
- Network Access
- Network Security
- Security
- VPN Replacement
- Zero Trust
- ZTNA
---
