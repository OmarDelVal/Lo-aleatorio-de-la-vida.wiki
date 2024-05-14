  lista_SUp1_2 = [i//j for i,j in zip(lista_py_total, lista_c_total)]
  lista_SUp1_3 = [i//j for i,j in zip(lista_py_total, lista_asm_total)]

  plt.plot(N_total, lista_py_total)
  plt.plot(N_total, lista_c_total)
  plt.plot(N_total, lista_asm_total)
  plt.xlabel('N')
  plt.ylabel('SpeedUP')
  plt.grid()
  plt.show()




def error_relativo(f, xs, n_terms):

    vector_calc = []
    for x in xs:
        vector_calc.append(f(x, n_terms))
    error_rel = abs(np.linalg.norm(np.asarray(vector_calc)-np.arctan(x)))/abs(np.linalg.norm(np.arctan(x)))
    return error_rel




import numpy as np
from time import perf_counter

def alternativa1(M,v):
  r = M.dot(v)
  return r

def alternativa2(M,v):
  r = np.zeros(len(v))
  for i in range(len(v)):
    suma = 0
    for j in range(len(v)):
      suma = M[i][j]*v[j]+suma
    r[i] = suma
  return r

def alternativa3(M,v):
  r = np.zeros(len(v))
  for i in range(len(v)):
    r[i] = M[i].dot(v)
  return r

def alternativa4(M_vector,v):
  r = np.zeros(len(v))
  for i in range(len(v)):
    suma = 0
    for j in range(len(v)):
      suma = M_vector[i*len(v)+j]*v[j]+suma
    r[i] = suma
  return r