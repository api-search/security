---
api_specs:
- filename: forgetreasury-com-openapi-generated.yml
  format: yaml
  label: Forge Treasury API
  slug: forgetreasury-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgetreasury-com/openapi/_ae-authored/forgetreasury-com-openapi-generated.yml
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
  domain: forgetreasury.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: forgetreasury.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- host: mcp.forgetreasury.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Forge Treasury Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forge Treasury, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Forge Treasury
provider_slug: forgetreasury-com
slug: forgetreasury-com-domain-security
source_filename: forgetreasury-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forgetreasury.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: mcp.forgetreasury.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: forgetreasury.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forgetreasury-com/security/forgetreasury-com-domain-security.yml
summary_line: DMARC
tags:
- Finance
- Treasury
- Artificial Intelligence
- USDC
- Base
- ERC-4626
---
