Welcome to the dracula-sentiment-node wiki!

## Performance
<pre>
Confusion table:
gs \ pred| positive| negative|  neutral
---------------------------------------
 positive|      923|      383|        0
 negative|      107|      375|        0
  neutral|        0|        0|        0


Scores:
class                          prec                   recall     fscore
positive          (923/1030) 0.8961        (923/1572) 0.5872     0.7095
negative           (375/758) 0.4947         (375/601) 0.6240     0.5519
neutral                (0/0) 0.0000          (0/1640) 0.0000     0.0000
-----------------------------------------------------------------------
average(pos and neg)                                             0.6307
</pre>

### Competition
<pre>
Confusion table:
gs \ pred| positive| negative|  neutral
---------------------------------------
 positive|      927|      115|      264
 negative|      103|      243|      136
  neutral|        0|        0|        0


Scores:
class                          prec                   recall     fscore
positive          (927/1030) 0.9000        (927/1572) 0.5897     0.7125
negative           (243/358) 0.6788         (243/601) 0.4043     0.5068
neutral              (0/400) 0.0000          (0/1640) 0.0000     0.0000
-----------------------------------------------------------------------
average(pos and neg)                                             0.6097
</pre>