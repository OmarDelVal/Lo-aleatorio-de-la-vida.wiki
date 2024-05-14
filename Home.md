Welcome to the Lo-aleatorio-de-la-vida wiki!


import random
import numpy as np

def crear_arreglo(tam):
  rango_min= -10
  rango_max= 10
  for _ in range(1):
    #a = np.random.randint(-10,11)*np.random.rand(3,4)
    #print(a)
    return np.asarray([np.random.uniform(rango_min, rango_max) for _ in range(tam)], dtype=np.float32)


a = np.random.rand(3,2)
print(a)


a = np.random.randint(5, size=(2, 4))
print(a)


a = np.random.randint(1, [3, 5, 10])
print(a)


np.random.randint([1, 3, 5, 7], [[10], [20]], dtype=np.uint8)


import numpy as np

# Define the range of floating-point numbers
lower_bound = 0.0  # Lower bound of the range
upper_bound = 10.0  # Upper bound of the range
array_size = (3, 3)  # Size of the array, for example, 3x3

# Generate the random array with floats within the specified range
random_array = np.random.uniform(lower_bound, upper_bound, size=array_size)

print(random_array)