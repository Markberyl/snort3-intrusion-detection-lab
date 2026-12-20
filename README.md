# Snort 3 Intrusion Detection Lab

A personal cybersecurity diploma lab on writing and interpreting Snort 3 alerts. I used local lab traffic to observe how protocol inspection, file identification, and simple detection thresholds turn network activity into events an analyst can review.

## What I tested

| Category | Lab observation | What the alert does not prove |
| --- | --- | --- |
| HTTP service detection | An HTTP request to a local web service produced an alert, even though the service was not on the default HTTP port. | An HTTP request is not necessarily hostile. |
| DNS query inspection | A query containing a test keyword matched the DNS rule. | A keyword match alone does not establish that a domain is malicious. |
| File identification | File-transfer alerts distinguished a test executable and a PDF. A separate rule matched a marker in a test file’s contents. | A file type or marker does not prove that a file is malware. |
| SSH service detection | A local SSH handshake produced a service-detection alert. | A handshake does not establish a successful login. |
| TCP scan detection | A threshold-based rule produced an alert for a burst of TCP SYN packets in the lab. | Repeated connection attempts may also arise from authorised monitoring or testing. |

## Example evidence

These are abbreviated labels and rule IDs from the lab write-up. Addresses, port tuples, and raw packet data are omitted.

```text
2100001  HTTP request detected
2100002  DNS query contains a test keyword
2100003  SSH session detected
2200001  Executable file observed
2200002  PDF file observed
2200003  Test marker matched inside a file
2000003  TCP port-scan pattern detected
```

## How I’d tune the detections

- Establish a baseline for normal traffic before choosing a threshold or deciding which alerts should page an analyst.
- Keep file-type and protocol alerts as context unless other evidence makes them suspicious.
- Scope detections to relevant lab or monitored assets. Document exceptions for approved management tools and confirm changes did not hide the events the rule was designed to detect.

## Scope and limitations

This is a write-up of a completed personal lab, not a production ruleset or a claim about real attacks. It does not include raw packet captures, organisation data, or instructor handouts. The example IDs show which rule fired; the alert still needs context and investigation.

## Evidence

[See the original lab screenshots and what each one demonstrates.](evidence/README.md)
