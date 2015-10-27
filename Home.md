# esp-lisp documentation

### functions

- t nil null? atom? symbol?
- cons car cdr setcar setcdr cons?
- list assoc length member map mapcar
- quote lambda progn func?
- string?
- if
- < = eq equal
- cond and or not
- * - + number? integer?
- set setq setqq
- read princ terpri
- eval evallist apply
- gc test

### commands

- hello = hello about
- help = give some help: list some symbols, and commands
- trace on / trace off = turns eval tracing on or off
- gc on / gc off = turn gc tracing on or off
- bye / ^D = leave esp-lisp

### define function

Currently, esp-lisp has no specific de/defun/define syntax, so just use:

    lisp> (setq plus (lambda (a b) (+ a b)))
    #func[]
    lisp> (plus 3 4)
    7

### lexical

    lisp> (setq a 9)
    9
    lisp> (setq topa (lambda () a))
    #func[]
    lisp> (topa)
    9
    lisp> (setq a 111)
    111
    lisp> a
    111
    lisp> (topa)
    111
    lisp> ((lambda (a) (+ a (topa))) 777)
    888

### real closures

    lisp> (setq mkints (lambda (b) (lambda ()(setq b (+ b 1))))))
    #func[]
    lisp> (setq next-int (mkints 5))
    #func[]
    lisp> (next-int)
    6
    lisp> (next-int)
    7

### note/example on eval

I think this is the "correct" behaviour.

    lisp> (setqq a b)
    b
    lisp> (setq b 3)
    3
    lisp> (setq x (list + 4 a))
    (#+ 4 b)
    lisp> (eval x)
    7



