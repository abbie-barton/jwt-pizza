# Incident: 2026-12-01 11-30-00

## Summary

```md
Between the hours of 8:00 and 11:30 on 2026-12-01, users encountered errors preventing them from ordering pizzas. The event was triggered by an outage of an external resource (JWT Pizza Factory service) between these hours because of a scheduled chaos test. No change was made to the JWT Pizza codebase - the solution was to end the chaos testing.

The event was not detected by our Grafana alerting system. It was detected by manual review of the Grafana dashboard which showed no pizza factory traffic. The team started working on the event by manually sending traffic to the pizza factory, resulting in error messages and a link that would end the chaos testing. This high severity incident affected 100% of users who tried to place an order - other functionality was unaffected.

There was no further impact such as support tickets, social media mentions, or calls to account managers, since the traffic during this time was simulated by a script.
```

## Detection
```md
This incident was detected because the team was checking for scheduled chaos testing to hit the site. Alerts had been set up correctly, but the script generating traffic hadn't been correctly set up. This meant that there were no test orders going to the pizza factory, so the Grafana alerts were never activated. This was noticed at around 11:20, resolved by making the script use a valid user, and then rectified through manual hits to the pizza factory.

Because the alerts weren't correctly set up, this delayed the response, and we have no record of when the incident started (though we know it started after 8:00). Now, we have a script that correctly generates traffic to the production site, and alerts and logs that will show us exactly when an incident occurs.
```

## Impact
```md
For potentially 3 hrs and 30 minutes between 8:00 MDT and 11:30 MDT on 12/01/26, our users experienced this incident.

This incident affected all of our customers, who experienced errors when ordering pizzas.
```

## Timeline

> [!NOTE]
> Detail the incident timeline. We recommend using UTC to standardize for timezones.
> Include any notable lead-up events, any starts of activity, the first known impact, and escalations. Note any decisions or changed made, and when the incident ended, along with any post-impact events of note.

```md
All times are MDT.

- _11:15_ - Team checks the Grafana dashboard to look for scheduled chaos 
- _11:25_ - Update script to generate traffic to the production site
- _11:27_ - Send manual pizza orders to the pizza factory
- _11:30_ - Use error message from pizza factory to end chaos
```

## Response
```md
When looking into the scheduled chaos testing, the on call engineer came online at 11:15 to Grafana. They used the dashboard and available alerts to debug the system, ending the chaos testing around 11:30.
```

## Root cause
```md
The root cause of not finding the chaos testing beginning earlier was the generate traffic script trying to generate traffic under an invalid user for the production site. The script and production database were updated so that it works correctly, allowing the Grafana logging and alerting to work as intended.
```

## Resolution
```md
The service was restored as soon as the link provided by the pizza factory was clicked (named followLinkToEndChaos), which ended the chaos testing. This was confirmed by the Grafana logs and alerts. This was successfully restored by noticing the error on the Grafana dashboard, tracing the error the the generate traffic script, fixing the script, and then doing manual testing to confirm the pizza factory error. The chaos was successfully ended by tracing the bug in the script and finding the source of the chaos coming from the pizza factory.
```

## Prevention
```md
Now that this script has been fixed, our Grafana alerts and logging are working and the team will be able to know if/when another incident happens.
```

## Action items
```md
1. When starting traffic scripts, ensure they are generating correct traffic with correct users
2. Set up Grafana alerts on potential incident revealing panels in the dashboard
```