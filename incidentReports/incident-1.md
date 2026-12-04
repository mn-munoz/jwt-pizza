# Incident Report: 2026-12-03 – Pizza Orders Failing at Factory

## Summary

On the morning of December 3rd, 2026, at 8:10 AM, during internal observation, a team member discovered a rising number of server-side errors (HTTP 500 and 503). These critical errors came from the factory side of the application and prevented any user from completing a pizza order during a chaos testing exercise. All other functionality on the website remained undisturbed. At around 8:20 AM, a report was filed with the team in charge of maintaining the factory, using the link given in the response bodies of the failed factory calls. Shortly after that, the incident was resolved.

## Detection

The incident was detected at 8:10 AM by internal observation of the Grafana dashboard, which showed a sharp increase in HTTP 500 and 503 responses in all factory-related operations ( in other words, ordering pizza).

## Impact

- **Duration:** From 8:10 (initial detection) to 8:26 (Grafana notification that the alert in the Logs board was resolved).
- **Users affected:** every user who attempted to place an order during the incident window.
- **Unaffected:** all other site functionality continued to work normally.

## Root Cause

The JWT Pizza Factory, an external service that the JWT Pizza Service depends on to create pizza orders, began rejecting pizza creation requests as part of a chaos testing exercise. The JWT Pizza Service code was working correctly. It passed the factory's failure back to the client as a server error, so users could not complete their orders.

## Resolution

1. **Confirmed the source:** Reviewing the service logs and the failed order responses showed that the errors came from the factory's response to the order request, not from the service.
2. **Reported the issue:** The response bodies of the failed factory calls included a report URL. Opening this URL reported the failure to the factory team, which ended the chaos exercise.
3. **Verified the fix:** A new test order was placed and completed successfully. The Grafana dashboard showed the error rate drop back to normal and successful purchases resume.

No code changes, rollbacks, or service restarts were needed on the JWT Pizza Service side.