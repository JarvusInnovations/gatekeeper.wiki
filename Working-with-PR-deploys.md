## Promote all accounts 

```bash
echo 'UPDATE gatekeeper.people SET AccountLevel = "Developer"' | hab pkg exec jarvus/gatekeeper-composite mysql
```