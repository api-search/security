---
api_specs:
- filename: thinksurance-notification-api-openapi.yml
  format: yaml
  label: Thinksurance Notification API
  slug: thinksurance-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinksurance/openapi/thinksurance-notification-api-openapi.yml
- filename: thinksurance-openviva-api-openapi.yml
  format: yaml
  label: Thinksurance Open VIVA API
  slug: thinksurance-openviva-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinksurance/openapi/thinksurance-openviva-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thinksurance.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: thinksurance.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Thinksurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thinksurance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Thinksurance
provider_slug: thinksurance
slug: thinksurance-domain-security
source_filename: thinksurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thinksurance.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: thinksurance.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thinksurance/security/thinksurance-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Insurance
- Insurtech
- Commercial Insurance
- Industrial Insurance
- Insurance Brokers
- Germany
---
