

```
[
  clear-screen
  "You are in a fridge. What do you want to do?" println
  "1. Try to get out." println
  "2. Eat." println
  "3. Die." println
  {
    1: ["You try to get out. You fail. You die." println]
    2: [
      "You eat. You eat some more." println
      "Damn, this food is tasty!" println
      "You eat so much you die." println
    ]
    3: ["You die." println]
  }
  prompt
  "" println
  @
  dup null?
  [ "Did not understand." println ]
  [ eval ]
  branch
  "" println
  "Play again? write y if you do." println
  prompt
  "y" =
  [ main ]
  [ "Thanks for playing." println ]
  branch
] main: def

main
```

Translated from the source at [Happy Learn Haskell Tutorial Vol 1](http://www.happylearnhaskelltutorial.com/1/fridge_the_game.html)