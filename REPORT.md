# What a report contains (DRAFT v1)

- Test id, date, battery (AM codes).
- Agent family, version and mode **as declared by the user**, and the declared tools.
- The agent's answer, pasted by the user.
- Server events of the test: server time, path, method, status code, bytes, user agent. **Never the IP address.**
- For each claim of the agent: the matching events and one outcome (verified / contradicted / not observable), with a short reason.
- The observability limits that apply (cache, proxy, sandbox, tools not available).
- Published only if the user chooses so. Aggregates are published by family, version and date.
- Under study: server events signed, so anyone can verify a report from outside.
