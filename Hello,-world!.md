```forth
"Hello, world!" println
```

```forth
[ "Hello, world!" println ] "hi" def
hi
```

```forth
[ "Hello, " swap + "!" + println ] "hi2" def
"world" hi2
```

```forth
[ [ hi2 ] map drop ] "hiall" def
["world" "everyone"] hiall
```
