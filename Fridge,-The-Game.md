

```
[
[
  clear-screen
  'You are in a fridge. What do you want to do?' println
  '1. Try to get out.' println
  '2. Eat.' println
  '3. Die.' println
  {
    1: ['You try to get out. You fail. You die.']
    2: [
      'You eat. You eat some more.'
      'Damn, this food is tasty!'
      'You eat so much you die.'
    ]
    3: ['You die.']
  }
  prompt
  @
  dup null?
  [ drop [ 'Did not understand.' ] ]
  when
  '' <<
  'Play again? write y if you do.' <<
  println: step
  prompt
  'y' =
  [ fridge-game ]
  [ 'Thanks for playing.' println clr ]
  branch
] fridge-game: def

fridge-game
```

Translated from the source at [Happy Learn Haskell Tutorial Vol 1](http://www.happylearnhaskelltutorial.com/1/fridge_the_game.html)