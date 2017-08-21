# MapPlaces

### Summary
MapPlaces is a generic, map based webapp.  It is intended as a starting point and reference for other apps.

Admin users "plot" places on the map.  Member users can sign up, search, and interact with these places.

Trello: https://trello.com/b/leqVvglR/mapplaces

## Index

- [User roles](https://github.com/dtonys/map-places/wiki#user-roles)
- [Pages](https://github.com/dtonys/map-places/wiki#pages)
- [APIs](https://github.com/dtonys/map-places/wiki#apis)
- [Data models](https://github.com/dtonys/map-places/wiki#data-models)

## API JSON format
// single object response
```
data: { obj1 }
```

// array response
```
data: {
  ...
  items: [ obj1, obj2 ]
}
```

// error response
```
error: [
  {
    code: '',
    message: '',
  }
]
```


## User Roles
  - `member`
  - `admin`

## Pages
### `/login`

### `/signup`

### `/view-places`

### `/plot-places`

## APIs

## Data models