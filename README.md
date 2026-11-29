# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Import the required libraries, such as os, numpy, and sys.
2. Read the number of unknown variables from the user and store it in n.
3. Create a NumPy array of size n x (n+1) and initialize it with zeros to store the augmented matrix.
4. Create a NumPy array of size n and initialize it with zeros to store the solution vector.
5. Read the coefficients and constant values of the augmented matrix from the user.
6. Apply the Gauss Elimination Method to convert the augmented matrix into an upper triangular matrix.
7. Check whether the pivot element is zero. If it is zero, display the message "Divide by zero detected"
8. Calculate the ratio and eliminate the elements below the pivot element.
9. Apply back substitution to calculate the values of the unknown variables.
10. Display the final solution of each variable using the print() statement.

## Program:
```
'''Program to solve a matrix using Gaussian elimination without partial pivoting.
Developed by: Harithra.K
RegisterNumber: 26012954
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
import sys 
n=int(input())
a=np.zeros((n,n+1))
x=np.zeros(n)
for i in range(n):
    for j in range(n+1):
        a[i][j]=float(input())
for i in range (n):
    if a[i][i]==0:
        sys.exit('Divide by zerp detected')
    for j in range (i+1,n):
        ratio=a[j][i]/a[i][i]
        for k in range (n+1):
            a[j][k]=a[j][k]-ratio*a[i][k]
x[n-1]=a[n-1][n]/a[n-1][n-1]
for i in range (n-2,-1,-1):
  x[i]=a[i][n]
    for j in range(i+1,n):
        x[i]=x[i]-a[i][j]*x[j]
    x[i]=x[i]/a[i][i]
for i in range(n):
    print ('X%d = %0.2f ' %(i,x[i]),end='')
/*
Program to find the solution of a matrix using Gaussian Elimination.

## Output:
```
<img width="1105" height="758" alt="Screenshot 2026-11-22 191743" src="https://github.com/user-attachments/assets/18d9f8a4-62d7-48ee-8adf-33d21e6484ef" />

<img width="1107" height="767" alt="Screenshot 2026-11-22 191801" src="https://github.com/user-attachments/assets/8203001b-fb10-4156-9d6b-1f20638786ac" />

<img width="897" height="332" alt="Screenshot 2026-11-22 191817" src="https://github.com/user-attachments/assets/ceebfb6e-836a-4e86-995c-d01c3d83ca27" />

<img width="953" height="765" alt="Screenshot 2026-11-22 191840" src="https://github.com/user-attachments/assets/72afcb4e-7c46-46f3-9723-dc9a774a13c3" />
```
## Result:

Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

