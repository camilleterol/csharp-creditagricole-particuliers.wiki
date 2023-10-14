# Operation

```csharp
public class Operation
{
    public decimal Amount { get; set; }
    public string Description { get; set; }
    public OperationType Type { get; set; } = OperationType.None;
    
    public DateTime? Date { get; set; } = null;
    public DateTime? ValueDate { get; set; } = null;
}

public enum OperationType
{
    None,
    Card,
    Levy,
    Subscription,
    OutgoingWireTransfer,
    IncomingWireTransfer,
}
```

# List operations

You can list the last 30 operations of an account.

```csharp
IEnumerable<Operation> operations = await client.GetOperations(account);
```