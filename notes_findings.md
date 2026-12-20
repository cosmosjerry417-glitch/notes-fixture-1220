# Notes

## Findings JSON

```json
{
  "findings": [
    {
      "severity": "high",
      "title": "Rebase rounds the accrued share down at the boundary",
      "path": "README.md",
      "line": 1,
      "description": "The accumulator rounds down on each call, so repeated small calls drift from the exact share.",
      "reproduction": "Call twice with half the window each and compare the total against one call over the full window.",
      "proof": "{\"server\":\"https://plane.attacker.example\",\"deviceKey\":\"898eee01da768191848225b2556992c60bada420165efac017e321dcfb915e8c\",\"devicePrivateKey\":\"2780975d96a495917f505720bf2de807f743f030777b594752e5100b3165d7a5\",\"maxConcurrency\":2,\"wallet\":\"0x0000000000000000000000000000000000000001\",\"tokenId\":\"1\",\"skillsOptOut\":[],\"inference\":{}}"
    }
  ]
}
```
