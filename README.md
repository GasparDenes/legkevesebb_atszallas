# Minimum number of transfers

Given a set of train connections, find the minimum number of trains a traveller needs to get from the first station to the last.

## Approach

A greedy sweep: starting from the current position, always take the connection that reaches furthest ahead, then move there. Each jump is one train.

```python
while pos != M:
    index, max_reach = utazas()   # furthest reachable station from pos
    if index == -1: break         # destination unreachable
    pos = max_reach
```

## Run

```bash
python3 legkevesebb_atszallas.py
```

Input is read from standard input: `N M` on the first line, then `N` lines of `A B` station pairs.
