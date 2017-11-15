# Word Box Problem
# Single threaded: iBoxer.py

Solution times

Size | Time (seconds) | Solution
------------ | ------------- | --------------
2 | 0.03 | Solution : [(0, 'aa'), (0, 'aa')]
3 | 0.05 | Solution : [(0, 'aah'), (3, 'aba'), (321, 'had')]
4 |  168.47 | Solution : [(0, 'aahs'), (5, 'abet'), (1388, 'heme'), (3039, 'stem')]

# Multi Threaded: ppiBoxer.py

Solution times

Size | Time (seconds) | Solution
------------ | ------------- | --------------
2 | 0.04 | Solution : [(0, 'aa'), (0, 'aa')]
  |      | Solution : [(0, 'aa'), (1, 'ad')]
  |      | Solution : [(0, 'aa'), (2, 'ae')]
  |      | Solution : [(0, 'aa'), (3, 'ah')]
3 | 0.12 | Solution : [(0, 'aah'), (305, 'gnu'), (0, 'aah')]
4 |  521 | Solution : [(0, 'aahs'), (519, 'clip'), (3157, 'tela'), (31, 'afar')]
  |      | Solution : [(0, 'aahs'), (514, 'clap'), (3147, 'tear'), (30, 'aery')]
  |      | Solution : [(0, 'aahs'), (514, 'clap'), (3157, 'tela'), (14, 'aces')]



Seems to go much slower, but why?

