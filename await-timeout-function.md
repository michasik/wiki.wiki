```
function timeout(ms) {
  return new Promise(resolve => setTimeout(resolve, ms))}}}
}
await Promise.all([timeout(3000)])
```