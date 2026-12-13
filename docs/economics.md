# Investment decision

Existing hardware is sunk cost. Measure incremental value before purchasing new hardware. Initial upgrade candidate: NVMe, then RAM if measured memory pressure requires it; GPU purchase only after benchmarking. A new 64 GB unified memory system is not a substitute for all frontier subscriptions.

Illustrative assumptions in VND: capex 80m; subscriptions 1.587m/month combined (not verified billing); 15W idle, 120W inference, 6h/day, electricity 3000/kWh, 3 years. Energy = (15*18+120*6)*1095/1000 = 1084.05 kWh; cost 3.252m. Cash outflow 83.252m before resale; subscriptions alone 57.132m over 36 months. If retaining all subscriptions, local capex and operating costs are incremental. With assumed resale 32m, local net cost 51.252m excluding financing and administration. At 6% annual cost of capital, use consistent discounted cash flows for investment approval.

Evaluate avoided paid API cost, incremental successful jobs, privacy/offline requirements, quality-adjusted latency, maintenance, training time and opportunity cost. Compare against existing local machines, not against zero local capacity. Track at least 30 days; no purchase authorized by this document.

Model progress may improve existing hardware usefulness while cloud prices fall. Benchmark fixed domain workloads across releases; do not assume future gains. Consider renting GPU for episodic training rather than buying capacity.
