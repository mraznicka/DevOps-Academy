# Section 3 – Thought Process: Production Went Down

## Scenario

The app is down in production. What do I do first?

## My approach

**Step 1 – Stay calm and gather basic information**

Before doing anything I would ask:
- What exactly is broken? Is the whole app down or just part of it?
- Since when is it down?
- Did anyone deploy or change something recently?
- I would immediately notify the rest of the team

**Step 2 – Check the application**

I would look at the logs to see if there are any errors:

```bash
kubectl get pods -n production
kubectl logs <pod-name> -n production --tail=100
```

I would look for errors like "cannot connect to database" or "out of memory".

**Step 3 – Check the infrastructure**

I would check if the servers are healthy and not overloaded:

```bash
kubectl top nodes
kubectl get events -n production
```

**Step 4 – Check recent changes**

Most outages happen right after a deployment or config change. I would check:

```bash
kubectl rollout history deployment/app -n production
git log --oneline -20
```

**Step 5 – Fix it**

If the problem was a bad deployment I would roll back:

```bash
kubectl rollout undo deployment/app -n production
```

The priority is to restore the service first, then investigate the root cause after.

**Step 6 – Communicate**

During the incident I would update the team every 5-10 minutes so everyone knows what is happening.

**Step 7 – Post-mortem**

After the service is restored I would write a short document with:
- Timeline of what happened
- Root cause
- How many users were affected
- What we did to fix it
- What we will do to prevent it next time
