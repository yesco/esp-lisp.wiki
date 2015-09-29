# esp-lisp documentation

### functions

- t nil
- cons car cdr setcar setcdr
- assoc
- quote
- lambda
- if
- < = eq
- * - + 

- set setq setqq
- read princ terpri
- eval evallist
- gc

### commands

- hello
- help
- trace on/trace off
- gc on/gc off
- bye

### define function

Currently, esp-lisp has no specific de/defun/define syntax, so just use:

lisp> (setq plus (lambda (a b) (+ a b)))
#func[]
lisp> (plus 3 4)
7

### real closures

lisp> (setq mkints (lambda (b) (lambda ()(setq b (+ b 1))))))
#func[]
lisp> (setq next-int (mkints 5))
#func[]
lisp> (next-int)
6
lisp> (next-int)
7


