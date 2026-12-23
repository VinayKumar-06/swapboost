# Reading a SwapBoost report

Run `swapboost --json status` for a snapshot. For ongoing measurements use `swapboost --json monitor --interval 2 --count 16`. Parse each output line separately.

### Illustrative excerpt

```json
{
  "snapshot": {
    "platform": "linux",
    "physical_total_bytes": 8589934592,
    "physical_available_bytes": 2147483648,
    "memory_some_stall_percent_avg10": 5.6
  },
  "pressure": "observing",
  "changes_applied": false
}
```

The excerpt omits other fields. Divide bytes by 1,073,741,824 to get GiB. This example has 8 GiB total and 2 GiB available. The stall measurement triggers observation. A single line does not establish sustained pressure.

- Keep missing values distinct from zero. A null stall reading means the measurement is unavailable.
- Use the emitted pressure state. The policy tracks elapsed time across samples and resets after a gap over ten seconds.
- Review `snapshot.limitations` and the top-level explanation before comparing machines. Avoid publishing host details in issue reports.

[Return to the commands](../README.md#commands)
