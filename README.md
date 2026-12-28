# Home mini-SOC

> **Status: planned.** Nothing is built yet. This page describes what I intend to do and how I will measure it. (December 2026)

A small security operations center for my own home network, built to answer two questions:

1. **If I attack my own machines, does my monitoring notice?**
2. **Can an AI model running locally help sort the alerts, and where does it fail?**

## Planned setup

| Part | Tool | Role |
|---|---|---|
| Monitoring | Wazuh 4.14, in Docker, on a home Linux server | Collects logs and raises alerts |
| Agents | One on the Linux server, one on a Windows 11 PC | Send their logs |
| AI triage | Ollama, on my own graphics card | Suggests a verdict for each alert. I make the decision |

No log leaves my home network.

## Part 1: attack, then check

For each test, I write down the alert I expect **before** running it.

| # | Harmless test on my own machines | MITRE ATT&CK | Detected? |
|---|---|---|---|
| 1 | Burst of failed SSH logins | T1110 | not run yet |
| 2 | Three wrong sudo passwords | T1548.003 | not run yet |
| 3 | Failed Windows logons | T1110 | not run yet |
| 4 | Change to a decoy file | T1565.001 | not run yet |
| 5 | Successful login at an unusual hour | T1078 | not run yet |
| 6 | Monitoring agent switched off | T1562.001 | not run yet |

## Part 2: test the AI

- I label each case myself first, without seeing the AI's answer.
- I compare the AI with a simple rule based on the alert level. If it does no better, it is not worth using.
- I count the incidents it misses, not only its overall score.
- I try to fool it with instructions hidden in a username (prompt injection).

## Roadmap

- [x] Define the questions and the test plan
- [ ] Install the monitoring server and the two agents
- [ ] Run the six tests and publish the results, including the failures
- [ ] Write my own detection rules
- [ ] Measure the AI against the simple rule
- [ ] Write a one-page incident report

## Ground rules

- I only test machines that I own.
- I never publish real logs, IP addresses or passwords.
- An AI assistant helps me prepare the scripts. I will only publish code that I have run and can explain.

## About me

I have been a sound engineer for thirteen years and I am moving into cybersecurity. My first step was [home-net-telemetry]([https://github.com/YOUR_USERNAME/home-net-telemetry](https://github.com/SMoSudo/home-net-telemetry)), a small project to see which services my own devices talk to. Ongoing
