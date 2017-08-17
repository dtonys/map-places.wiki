### single object response
```
{
  data: {
   ...obj1
  }
}
```

### array response
```
{
  data: {
    page: 1,
    has_next: true,
    has_prev: true,
    items: [ { ...obj1}, { ...obj2} ]
  }
}
```

### error response
```
{
  error: [
    {
      code: 'NOT_FOUND',
      message: 'User not found',
    },
    { ...error2 },
    { ...error3 },
  ]
}
```

### empty success response
```
{
  data: null
}
```