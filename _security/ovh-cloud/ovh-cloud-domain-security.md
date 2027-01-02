---
api_specs:
- filename: ovh-cloud-cloud-api-openapi.yml
  format: yaml
  label: OVH Cloud API
  slug: ovh-cloud-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ovh-cloud/openapi/ovh-cloud-cloud-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ovhcloud.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 28 09:17:55 2027 GMT
  host: us.ovhcloud.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 21 09:22:47 2027 GMT
  host: api.us.ovhcloud.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OVH Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OVH Cloud, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OVH Cloud
provider_slug: ovh-cloud
slug: ovh-cloud-domain-security
source_filename: ovh-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: us.ovhcloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 28 09:17:55 2027 GMT\n  hsts: false\n- host: api.us.ovhcloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 21 09:22:47 2027 GMT\n  hsts: false\ndomains:\n- domain: ovhcloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ovh-cloud/security/ovh-cloud-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Cloud
- Compute
- Servers
- Hosting
---
