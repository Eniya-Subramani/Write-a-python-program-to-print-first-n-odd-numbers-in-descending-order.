n=int(input("Enter the Limit"))
if n%2==0:
    for i in range(n-1,0,-2):
        print(i)
    else:
        for i in range(n,0,-2):
            print(i)

OUTPUT:

Enter the Limit:10                                    
9
7
5
3
1
10
8
6
4
2
Enter the Limit:4
3
1
4
2
