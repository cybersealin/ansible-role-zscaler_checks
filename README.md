# ansible-role-zscaler_checks

Ansible role for basic Zscaler readiness checks on Linux hosts. It checks DNS resolution and HTTPS reachability to the Zscaler cloud before you roll out ZIA or ZPA.

Maintained by [Cyber Seal Infosec Solutions](https://www.thecyberseal.com/), Hyderabad.

## What it checks

- DNS resolution for the Zscaler cloud
- HTTPS reachability to the Zscaler cloud
- Prints a short pass/fail summary

## Usage

```yaml
- hosts: all
  roles:
    - cybersealin.zscaler_checks
```

## Need Zscaler help?

Cyber Seal provides managed Zscaler services, including ZIA, ZPA and ZDX design, deployment, hypercare and 24x7 support.

Learn more: [Managed Zscaler Services (ZIA, ZPA, ZDX)](https://www.thecyberseal.com/services/zscaler)

## License

MIT
