# SOC Automation Pipeline: Wazuh and n8n

This project connects Wazuh with n8n to automate the first stage of SOC alert triage.

The workflow retrieves alerts from the Wazuh Indexer, converts Windows and Linux events into a consistent format, assigns a severity and risk score, checks whether an event matches a suppression rule, and routes the result to the correct path. Processed alerts can then be stored in PostgreSQL, with an optional webhook for high-priority cases.

## Workflow

```text
Wazuh alerts
    |
    v
Extract and normalize event fields
    |
    v
Severity and risk classification
    |
    v
False-positive suppression check
    |
    +--> Suppressed
    +--> Analyst review
    +--> Escalated + optional webhook
    |
    v
PostgreSQL
```

## Main functions

- Collect alerts from the Wazuh Indexer
- Parse Windows Event Logs and Linux syslog fields
- Normalize alert data for consistent handling
- Classify alerts by severity and risk score
- Suppress known benign activity
- Route high-priority events for escalation
- Store processed alerts in PostgreSQL
- Send critical alerts to an external webhook when configured

## Tools used

- Wazuh SIEM
- Wazuh Indexer API
- n8n
- PostgreSQL
- Windows Event Logs
- Linux syslog

## Repository contents

```text
SOC-Automation-Wazuh-n8n/
├── README.md
└── workflow/
    └── soc-automation-reconstructed.json
```

## Importing the workflow

1. Open n8n.
2. Create a new workflow.
3. Choose **Import from File**.
4. Select `workflow/soc-automation-reconstructed.json`.
5. Add the Wazuh Indexer HTTP credentials.
6. Add the PostgreSQL credential to the three storage nodes.
7. Review the values in the `Configuration` node.
8. Run the workflow manually before enabling the schedule.

## Configuration

The workflow expects access to a Wazuh Indexer and a PostgreSQL database. Review the following items after import:

- Wazuh Indexer URL
- Wazuh alert index pattern
- Search time range
- TLS verification settings
- PostgreSQL connection
- Optional escalation webhook URL
- Suppression rules and severity thresholds

## About the workflow file

The original n8n export was no longer available. The workflow included here was rebuilt from the project notes and the original processing logic, then tested in n8n using sample Wazuh alerts. It is not presented as the original export.

## Security notes

- Do not commit Wazuh, database, or webhook credentials.
- Use a dedicated read-only account when retrieving alerts.
- Keep TLS verification enabled outside a local lab.
- Review suppression rules carefully to avoid hiding valid incidents.

## Author

Seif Ahmed Maghrabi
