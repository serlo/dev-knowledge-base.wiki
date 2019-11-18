## Best practices

## Troubleshooting

### My pod can't find another (internal or external) service

There a couple of things to consider when DNS / IP addresses don't work correctly
- Check if the issue only occurs on pods on a specific node. One way to determine the node your pods is `kubectl get pods --output wide` (with `--all-namespaces` or `--namespace foo`).
- If the problem only occurs on specific nodes, the node is most likely broken (this is especially true if the `node-health` pod for that specific node fails. The health check doesn't cover all possible cases though). Nudge @inyono to replace that node
- If the problem occurs on all nodes, the problem might be in your app or in the other service. You might check whether you can reach other services via the same method (i.e. if Cluster-internal IP addresses don't seem to work, check if you can access other Cluster-internal IP addresses)


