Workshop
========

Grounding activity
------------------

Make sense of this program -

.. code:: racket

   (define (run max-number)
      (displayln "Let's play a number guessing game.")
      (display "I'll pick a number from 1 to ") (display max-number) (displayln ".")
      (displayln "You have to guess it in the fewest attempts you can.")
      (define random-number (random 1 (+ 1 max-number)))
      (define user-input (box #f))
      (display "Your guess: ")
      (let loop ([attempts 1])
          (set-box! user-input (read))
          (if (= (unbox user-input) random-number)
              (begin (display "You guessed it in ")
                     (display attempts)
                     (displayln "attempts!"))
              (if (< (unbox user-input) random-number)
                  (begin (display "It's higher. Guess again: ")
                         (loop (+ 1 attempts)))
                  (begin (display "It's lower. Guess again: ")
                         (loop (+ 1 attempts)))))))


