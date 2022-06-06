```c
// while(condition)
//   body
goto
  [while-loop-label]
    while-loop-label.backward > continue
    while-loop-label.forward TRUE > break
    seq > @
      if
        condition
        seq > @
          body
          continue
          TRUE
      TRUE


// do-while(condition)
//   body
goto
  [do-while-loop-label-1]
    do-while-loop-label-1.forward TRUE > break
    seq > @
      goto
        [do-while-loop-label-2]
          do-while-loop-label-2.forward TRUE > continue
          seq > @
            body
      if
        condition
        do-while-loop-label-1.backward


// for(init;condition;loop-expression)
//   body
init
goto
  [for-loop-label-1]
    for-loop-label-1.forward TRUE > break
    if > @
      condition
      seq
        goto
          [for-loop-label-2]
            for-loop-label-2.forward TRUE > continue
            seq > @
              body
              TRUE
        loop-expression
        for-loop-label-1.backward
        TRUE
```