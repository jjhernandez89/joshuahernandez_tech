---
title: "Iterating Over Dictionary Keys"
author: "Joshua Hernandez"
date: 2017-12-20T11:53:49-07:00
description: "Iterating over dictionary keys using Python."
type: technical_note
draft: false
---
## Create A Dictionary


```python
Officers = {'Michael Mulligan': 'Red Army',
            'Steven Johnson': 'Blue Army',
            'Jessica Billars': 'Green Army',
            'Sodoni Dogla': 'Purple Army',
            'Josh Jefferson': 'Orange Army'}
```


```python
Officers
```




    {'Josh Jefferson': 'Orange Army',
     'Jessica Billars': 'Green Army',
     'Michael Mulligan': 'Red Army',
     'Sodoni Dogla': 'Purple Army',
     'Steven Johnson': 'Blue Army'}



## Use Dictionary Comprehension


```python
# Display all dictionary entries where the key doesn't start with 'Josh'
{keys : Officers[keys] for keys in Officers if not keys.startswith('Josh')}
```




    {'Jessica Billars': 'Green Army',
     'Michael Mulligan': 'Red Army',
     'Sodoni Dogla': 'Purple Army',
     'Steven Johnson': 'Blue Army'}



Notice that the entry for 'Josh Jefferson' is not returned.
