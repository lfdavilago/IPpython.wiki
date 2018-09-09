Welcome to the IPpython wiki!
`import itertools as itr
import numpy as np
import matplotlib.pyplot as plt
import pandas as pn`
`def insertionSort(List):
    steps = 1
    for i in range(1,len(List)):
        temp = List[i]
        while i > 0 and temp < List[i - 1]:
            List[i] = List[i - 1]
            i = i - 1
            steps = steps + 3
        List[i] = temp
        steps = steps + 5
    return steps`


