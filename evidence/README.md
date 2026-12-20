# Evidence: Snort 3 lab captures

These are crops of the original coursework screenshots from the local lab, not recreated terminal output. Crops omit the terminal prompt and unrelated output. The visible IP address `127.0.0.1` is loopback.

## E01 · Configuration validation

![Snort reports successful configuration validation with zero warnings](snort-configuration-validation.png)

This shows Snort accepted the configuration in that run. It does not show that every rule fired.

## E02 · Loopback detection output

![Snort reports test TCP port-scan alerts on loopback](snort-loopback-detection.png)

The test rule `1:2000003:1` fired on loopback traffic. This is evidence of detection in the lab, not an intrusion against a real host.

## E03 · Local HTTP requests

![Local HTTP access log showing successful requests for test files](snort-loopback-http-requests.png)

The local service logged successful HTTP requests, including requests for PDF and executable test files. This corroborates the traffic used in the lab; this screenshot is a server log, not a Snort file-identification alert.
