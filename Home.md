`import numpy as np
import math

#Solo se va aplicar si tiene una fijacion paralela ( la base tiene que estar en 0 gradoas )



#Valores del ejemplo de clase 

#L1
d = 11.3   #2
#L2
a = 4.1   #4
#L3
b = 10.4   #2.5
#L4
c = 8.2    #3.5


'''

#----------------------------------------------------

#L1
d = float(input( "Ingrese el valor de d:  " ) )
#L2
a = float(input( "Ingrese el valor de a:  " ) )
#L3
b = float(input( "Ingrese el valor de b:  " ) )
#L4
c = float(input( "Ingrese el valor de c:  " ) )

print("\n\n")
#-----------------------------------------------------


'''


pi = math.pi

#----------------------------------------------------------
'''

angulo = float(input( "Ingrese el valor del angulo :  " ) )

teta = (angulo) * (pi/180)

'''
#----------------------------------------------------------


teta = (80) * (pi/180)





k1 = d / a
k2 = d / c
k3 = ( (a)*(a) - (b)*(b) + (c)*(c) + (d)*(d) ) / ((2)*(a)*(c))

A = (np.cos(teta)) - k1 - (k2 * (np.cos(teta)) ) + k3

B = (-2)*(np.sin(teta))

C = (k1) - ( (k2 +1 )* (np.cos (teta)) ) + k3




print ("K1 =", k1)

print ("K2 =", k2)

print ("K3 =", k3)

print ("A =", A)

print ("B =", B)

print ("C =", C)


teta4 = (2.0)* (np.arctan( ( (- B ) - math.sqrt (   (B)*(B) - (4.0)*(A)*(C)     )   ) / ( (2.0)*(A) )  ))

tetaa4 = teta4 * ( 180 / pi)

teta4r = round(tetaa4,3)


tetac4 = (2.0)* (np.arctan( ( (- B ) + math.sqrt (   (B)*(B) - (4.0)*(A)*(C)     )   ) / ( (2.0)*(A) )  ))

tetaac4 = tetac4 * ( 180 / pi)




print( "Teta 4 = ", teta4r)
print("Teta 4 prima = ", tetaac4)



k4 = d/b

k5 = (  (c)*(c) - (d)*(d) - (a)*(a) - (b)*(b) ) / (   (2)*(a)*(b)   )


print ("K4 = ", k4)
print ("K5 = ", k5)


D = ( np.cos(teta) ) - (k1) + (k4) * ( np.cos(teta) ) + k5

E = (-2) * ( np.sin ( teta) )

F = (k1) + ( k4 -1 ) * ( np.cos ( teta ) ) + k5


print("D = ", D)
print("E = ", E)
print("F = ", F)

teta3 = (2.0) * np.arctan(    (np.arctan( ( (- E ) - math.sqrt (   (E)*(E) - (4.0)*(D)*(F)     )   ) / ( (2.0)*(D) )  ))       )

#teta4 = (2.0)* (np.arctan( ( (- B ) - math.sqrt (   (B)*(B) - (4.0)*(A)*(C)     )   ) / ( (2.0)*(A) )  ))


tetaa3 = teta3 * ( 180 / pi)

teta33 = (2.0) * np.arctan(    (np.arctan( ( (- E ) + math.sqrt (   (E)*(E) - (4.0)*(D)*(F)     )   ) / ( (2.0)*(D) )  ))       )


tetac3 = teta33* ( 180 / pi)


teta3r = round (tetaa3,4)

#batbatch

print ("Teta 3 = ",teta3r)

print ("Teta 3 prima = ",tetac3)`
