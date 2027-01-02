---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brandywinerealty.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - microsoft
hosts:
- cert_expires: Mar  9 22:12:38 2027 GMT
  host: www.brandywinerealty.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Brandywine Realty Trust Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brandywine Realty Trust, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Brandywine Realty Trust
provider_slug: brandywine-realty-trust
slug: brandywine-realty-trust-domain-security
source_filename: brandywine-realty-trust-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brandywinerealty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:12:38 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: brandywinerealty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brandywine-realty-trust/security/brandywine-realty-trust-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commercial Real Estate
- Life Science Real Estate
- Mixed-Use Development
- Office
- Philadelphia
- REIT
- Real Estate
---
