INCIDENT RESPONSE AND RECOMMENDATIONS

Incident: Suspicious SSH Authentication Attempts
Host: kachilda
Date: 03 December 2026

1. IMMEDIATE RESPONSE

- Confirm the failed login attempts using system logs.
- Review the corresponding Wazuh security alerts.
- Identify the source IP address and attempted username.
- Check whether any successful login occurred.

2. SECURITY RECOMMENDATIONS

- Monitor SSH authentication logs regularly.
- Use strong passwords and consider SSH key-based authentication.
- Disable unnecessary SSH access.
- Restrict SSH connections to trusted sources where possible.
- Configure alerts for repeated failed login attempts.
- Review successful and unsuccessful authentication events.

3. CONCLUSION

The investigation confirmed that Wazuh detected the controlled failed SSH login attempts.

No successful unauthorized login was established during this test. Continued monitoring and appropriate SSH security controls are recommended.
