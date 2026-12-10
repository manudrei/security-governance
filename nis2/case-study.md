# Dispatch continuity assessment

A fictional service prepares dispatch instructions for one scheduled collection. The process owner can absorb eight hours of interruption and reconstruct up to four hours of transactions. Beyond either limit, dispatch must reconcile records manually before releasing consignments. These are scenario assumptions. All evidence below is synthetic.

## What was tested

The review covers one service, one recovery exercise and both critical external dependencies. The wider catalogue contains 26 assessment objectives. Only B01 and S01 were sampled. The unit of analysis is the service. No entity classification is asserted.

| Evidence | Record inspected | Observation |
| --- | --- | --- |
| EX-E01 | Recovery procedure and copy log | The procedure sets an eight-hour recovery target and a four-hour data-loss target. All six scheduled copies in the sampled day completed. |
| EX-E03 | Timed recovery exercise | Interruption at 08:00. Latest recovered transaction at 06:00. Dispatch owner released the first reconciled instruction at 17:30. Reconciliation occupied the final three hours. |
| EX-E02 | Critical dependency register and review records at day 0 | D1 supports scheduled collection and has a signed review from day −40. D2 provides fallback collection and was last reviewed on day −410. Both are subject to an internal 365-day review interval. Neither has a recorded exception. |

## Findings and decisions

**B01 · Recovery.** Data loss was two hours against a four-hour target. Service recovery took nine hours and thirty minutes against eight hours. Copy completion alone would have missed the breach. Design includes both targets. Operation met one of two. Give this finding first priority because an exercise reproduced a missed dispatch window. Test a revised reconciliation sequence with the dispatch owner before accepting closure.

**S01 · Supplier oversight.** The review interval and ownership are defined. One of two critical dependencies was overdue by 45 days. This establishes a lapse in oversight. The provider's ability to collect remains unknown. Obtain current capacity evidence and exercise the fallback arrangement. Escalate a failed exercise to the process owner for a sourcing decision.

[Evidence register](evidence-register.csv) · [Gap analysis](gap-analysis.csv) · [Actions and closure criteria](remediation-plan.csv)
