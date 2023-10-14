# Account

```csharp
public class Account
{
    public int Id { get; set; }
    public string ContractId { get; set; }
    public int FamilyCode { get; set; }
    
    public decimal Balance { get; set; }
    public long Number { get; set; }
}
```

# List accounts

You can get a list of the primary and saving accounts.

```csharp
Accounts accounts = await client.GetAccounts();
```