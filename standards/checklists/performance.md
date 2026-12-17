# Performance and Scalability Review

- [ ] Expected load is stated (users, requests, data volume, peaks) and sourced from the client.
- [ ] Targets are measurable (response time, throughput, error rate) and agreed.
- [ ] Peak windows are identified (for example, a daily rush) and designed for.
- [ ] Heavy work is done off the request path (queues, schedulers) where needed.
- [ ] Queries and indexes reviewed against real access patterns; no unbounded lists.
- [ ] Mobile/low-network behaviour: payload size, caching, offline queue, retry with backoff.
- [ ] Load or stress test planned for the riskiest flows, with pass/fail thresholds.
- [ ] Capacity and cost at launch scale and at 10x are estimated.
- [ ] Monitoring and alerts exist for the agreed targets.
